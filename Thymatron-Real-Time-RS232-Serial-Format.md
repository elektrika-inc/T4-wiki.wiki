* [RS232 Port Settings](#rs232-port-settings)
* [Data Stream](#data-stream)
* [Auto\-Upload](#auto-upload)
* [CRC](#crc)
  * [Java Code to Compute 16\-bit CRC](#java-code-to-compute-16-bit-crc)

### RS232 Port Settings ###

| Setting       |                 Value                         |
| --------------| --------------------------------------------- |
| Baud Rate     | 38400                                         |
| Parity        | None                                          |
| Stop Bit      | 1                                             |
| Flow Control  | RTSCTS (XON = 0x11, XOFF = 0x13, XERR = 0x12) |

### Data Stream ###

During all real-time transmission, the data format is a series of 16-bit words, with no
headers. The format of each word, in bits, is:

```  
         |cccvvvvvvvvvvvvv|
    bit: |15             0|
    
     c: 3-bits of channel # (000 = #1, 001 = #2, 002 = #3, 003 = #4)
     v: 13-bits of A/D value, in signed 2's complement format
```

This 16-bit word is sent in little-endian format; that is, the byte containing the eight
least-significant value bits is sent *before* the byte containing the channel # bits and
five most-significant value bits.

Since the RS232 protocol is byte-oriented, you must take care to ensure you are reading
the proper byte as the high byte of the 16-bit word, and the proper byte as the low byte.
The heuristic to do this is to examine a number of bytes, and check that the channel # in
the high byte is progressing in sequence, 0, 1, 2, 3, 0, 1, 2, 3, etc.

### Auto-Upload ###

When the Thymatron is in auto-upload mode and upload commences, the real-time data stream
will be interrupted by a large block (512+ bytes) of `0xF4` bytes. Following this block,
the first byte that is not `0xF4` will be the start of the upload data, which is given in
the [Genie (.DAT) File Format][1] document (keep an eye on the notes that detail how the
Thymatron byte stream differs from a saved .DAT file, particularly with respect to
floats).

As of this writing (2017/10/9) the maximum size of this auto-upload data is slightly less
than 2^21 (2_097_152) bytes.

### CRC ###

When you are parsing the upload data, if you encounter an `END_TYPE` (`0xFC`) record type,
the next two bytes will be a 16-bit CRC of the upload data (including the `END_TYPE`
byte), MSB-first. Following the CRC, real-time monitoring and transmission may commence.

Included below are sample Java methods that calculate a 16-bit CRC in a method compatible
with the Thymatron.

----------------

[1]: https://app.box.com/s/cbc2c951e667945b96cf

#### Java Code to Compute 16-bit CRC ####

```java
  /* 
   *  single byte CRC sum calculation
   *  'k' is the initial CRC value.
   *  
   *  Returns the new CRC after processing 'c'
   */
  private static short crc(byte c, short k) {
      short n, m;
      m = (short)((short)c << 8);
      for (int i = 0; i < 8; i++) {
          n = (short)(m ^ k);
          if ((n & 0x8000) != 0)
              n = (short)0x0810;
          else
              n = 0;
          k ^= n;
          k <<= 1;
          m <<= 1;
          if (n != 0)
              k |= 1;
      }
      return k;
  }
  
  
  /*
   *  crc_buf() uses crc() to compute the crc of a buffer of bytes
   *  of size `n' starting at `offset'
   */
  private static short crc_buf(byte [] buffer, int offset, int n, short init_crc) {
      short k = init_crc;
      for (int i = 0; i < n; i++)
          k = crc(buffer[i+offset], k);
      return k;
  }
```
