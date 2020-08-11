* [Encoding of Payload Data](#encoding-of-payload-data)
* [Calibration Coefficients for Channels 1\-4](#calibration-coefficients-for-channels-1-4)
    * [CALIBRATION\_COEF\_TYPE](#calibration_coef_type)
* [Text Types](#text-types)
    * [REPORT\_TEXT\_TYPE](#report_text_type)
    * [TREATMENT\_PROGRAM\_TYPE](#treatment_program_type)
    * [TREATMENT\_NAME\_REPORT\_TYPE](#treatment_name_report_type)
    * [Example of Text Type](#example-of-text-type)
* [Summary Information](#summary-information)
    * [VERSION\_TYPE](#version_type)
* [Power Cross\-Spectrum](#power-cross-spectrum)
    * [POWER\_TYPE](#power_type)
* [Indicators of Collection Status](#indicators-of-collection-status)
    * [BASELINE\_TYPE](#baseline_type)
    * [POSTTREAT\_TYPE](#posttreat_type)
* [Indicator of Seizure Status](#indicator-of-seizure-status)
    * [EEG\_SEIZURE\_TYPE](#eeg_seizure_type)
* [End of Collection Indicator](#end-of-collection-indicator)
    * [ENDPOSTTREAT\_TYPE](#endposttreat_type)

## Encoding of Payload Data ##

For the types with payload data (calibration coefficients, text, summary info,
and power) the payload is sent 4 bits at a time in the least-significant nibble
of each byte, with the high 4 bits containing the marker type. This prevents any
special data from being misinterpreted as normal trace data, which never has the
highest bit set to 1. Additionally, each marker type will occupy at least 8
bytes in the RS232 stream.

Integer data are sent in little-endian (LSB-first) byte order, and for each byte
the less-significant nibble first. Floats are sent in big-endian byte order, with
the the more-significant nibble first.

In the following catalog of marker types, a `Q` represents the nibble that
contains the payload, in the integer or float encoding given above.

## Calibration Coefficients for Channels 1-4 ##

#### CALIBRATION_COEF_TYPE ####
*Marker Byte*: `0x8Q`\
*Payload*: 4 floats, representing the coefficients for Ch1-4, in that order.

An example:
    
In IEEE 754 floating-point single-precision bit layout, these float values are represented by these bit values:
        
    1.0f -> 0x3f800000
    1.1f -> 0x3f8ccccd
    1.2f -> 0x3f99999a
    1.3f -> 0x3fa66666
        
Let's assume these are the coefficients for channels 1 through 4.
    
So this would be the 32-byte RS232 stream that the T4 would send to indicate the calibration coefficients:

    0x83, 0x8f, 0x88, 0x80, 0x80, 0x80, 0x80, 0x80,
    0x83, 0x8f, 0x88, 0x8c, 0x8c, 0x8c, 0x8c, 0x8d,
    0x83, 0x8f, 0x89, 0x89, 0x89, 0x89, 0x89, 0x8a,
    0x83, 0x8f, 0x8a, 0x86, 0x86, 0x86, 0x86, 0x86
     
It always sends all 4-channels of calibration coefficients.

## Text Types ##

These are strings in `CP1252` (aka Windows-1252) encoding. If any of the strings
is shorter than 4 characters, it is padded with trailing 0 bytes so that the
RS232 marker length is at least 8 bytes. Each string is terminated by an
`END_TYPE` (`0xFC`) marker byte.

#### REPORT_TEXT_TYPE ####

*Marker Byte*: `0x9Q` \
*Payload*: A line of the treatment report, in CSV format.

`REPORT_TEXT_TYPE` payloads are multi-line CSV strings comprising the treatment
summary. Each line is terminated with `\r` (CP1252 `0x0D`, or payload bytes `0x9D,0x90`),
and the report as a whole is terminated by `0xFC`, as with other text types.

#### TREATMENT_PROGRAM_TYPE ####

*Marker Byte*: `0xAQ` \
*Payload* : The name of the selected treatment program, as a simple string.
  
#### TREATMENT_NAME_REPORT_TYPE ####

*Marker Byte*: `0xBQ` \
*Payload*: The name of the Thymatron device as set in the factory or by Genie, as a simple string.

#### Example of Text Type ####

I'll give an example of `REPORT_TEXT_TYPE`:

The CP1252 bytes corresponding to the CSV string

    "% Energy Set",55," %"

are

    0x22, 0x25, 0x20, 0x45, 0x6E, 0x65, 0x72, 0x67,
    0x79, 0x20, 0x53, 0x65, 0x74, 0x22, 0x2C, 0x35,
    0x35, 0x2C, 0x22, 0x20, 0x25, 0x22
    
So when the Thymatron sends this report text, it will send this 47-byte
stream (note that the least-significant 4-bits of each character are sent
first):

    0x92, 0x92, 0x95, 0x92, 0x90, 0x92, 0x95, 0x94,
    0x9E, 0x96, 0x95, 0x96, 0x92, 0x97, 0x97, 0x96,
    0x99, 0x97, 0x90, 0x92, 0x93, 0x95, 0x95, 0x96,
    0x94, 0x97, 0x92, 0x92, 0x9C, 0x92, 0x95, 0x93,
    0x95, 0x93, 0x9C, 0x92, 0x92, 0x92, 0x90, 0x92,
    0x95, 0x92, 0x92, 0x92, 0x9D, 0x90, 0xFC
    
The `0x9D`, `0x90` is the carriage return at the end of the line, and `0xFC` is
an `END_TYPE` byte marking the end of the text record.


## Summary Information ##

#### VERSION_TYPE ####

*Marker Byte*: `0xCQ`\
*Payload*:

* Byte 0: version of transmission format
* Byte 1: a bitmask of various flags (see Genie DAT Format Specification)

	  bit 0: S_INTERRUPT
	  bit 1: S_ALARM_SIGNAL
	  bit 2: S_ALARM_TEST
	  bit 3: S_BASE
	  bit 4: S_EEGSEIZ
  
* Bytes 2,3: 16-bit integer, `SEIZSEG`, total # of seizure segments
* Bytes 4,5: 16-bit integer, `TOTAL12`, the # of segments for channels 1-2
 
## Power Cross-Spectrum  ##

#### POWER_TYPE ####

*Marker Byte*: `0xDQ` \
*Payload*:

*(This section still needs to be elaborated)*

    // This is a real time analog of FLOATSET_TYPE
    // for TOTAL12_SET, SEIZURE12_SET, (ch34  EEG )TOTAL34_SET, SEIZURE_SET34
    // all 32 bins (0.78 - 25.0 Hz) of EEGs fft cross-spectrum in sequence:
    // 32 bins of TOTAL12_SET - Power0, Power1, CorReal, CorIm,
    // 32 bins of SEIZURE12_SET - Power0, Power1, CorReal, CorIm,
    // 32 bins of TOTAL34_SET - Power0, Power1 CorReal, CorIm,
    // 32 bins of SEIZURE34_SET - Power0, Power1, CorReal, CorIm,
    
The list of `0xDQ` bytes is terminated by a `0xFC` byte.

## Indicators of Collection Status ##

#### BASELINE_TYPE ####

Indicates the Thymatron is collecting baseline

*Marker Byte*: `0xF0` or `0xF1`

`0xF0` = channels 3/4 are EMG/ECG \
`0xF1` = channels 3/4 are EEG3/EEG4

#### POSTTREAT_TYPE ####

Indicates the Thymatron is collecting post-treatment data

*Marker Byte*: `0xF2` or `0xF3`

`0xF2` = channels 3/4 are EMG/ECG \
`0xF3` = channels 3/4 are EEG3/EEG4

	
## Indicator of Seizure Status ##

#### EEG_SEIZURE_TYPE ####

*Marker Byte*: `0xFA` or `0xFB`

`0xFA` = the post-treatment segment is *not* a seizure segment \
`0xFB` = the post-treatment segment *is* a seizure segment
 
One marker byte is sent for each post-treatment segment, that is, the segments
following the `POSTTREAT_TYPE` message, which itself separates the baseline and
post-treatment data. If there are fewer than 8 post-treatment segments, then
additional `0xFA` bytes will be sent to ensure there are 8 marker bytes. The list
of `0xFA` and `0xFB` bytes is terminated by a `0xFC` byte.
 

## End of Collection Indicator ##

#### ENDPOSTTREAT_TYPE ####

*Marker Byte*: `0xF5`

Indicates that the Thymatron has stopped collecting, in the case that autoupload mode
is not enabled (and thus that no `UPLOAD_TYPE` markers were sent)

