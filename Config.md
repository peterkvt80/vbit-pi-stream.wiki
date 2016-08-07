# VBIT config file format

The vbit.conf file is read from the active page files directory when VBIT starts. It is an ini-style config format where any line beginning with a semicolon is treated as a comment.

Config options are set using a `label=value` format. There should be no whitespace on a config line and a line may not contain both a config option and a comment.

The file `example-vbit.conf` contains examples of each config option which can be activated by removing the comment marker from the line.

## Header row
The contents of the header row for the teletext service is generated on-the-fly by VBIT based on a header template. This header template can be set by the config option `header_template` and **must be exactly 32 bytes long**
The template may contain the following substitutions for the page number and date/time values:
* `%%#` 3 digit magazine and page number.
* `%%a` 3 character day name. e.g. `Sun`
* `%%b` 3 character month name. e.g. `Aug`
* `%d` Day number with leading zero. e.g. `07`
* `%e` Day number without leading zero (space padded). e.g. ` 7`
* `%m` 2 digit month number.
* `%y` 2 digit year number.
* `%H` Hours.
* `%M` Minutes.
* `%S` Seconds.

The template may also contain teletext control codes for example alphanumeric colour. These bytes should have bit 7 set. e.g. the byte `0x83` will be interpreted as the alpha-yellow control code.

By convention the last eight bytes of the header are used for a clock.

## Initial page number
The initial page number of the teletext service may be specified using the `initial_teletext_page` config option. This defines the magazine, page, and subcode, sent in Broadcast Service Data Packets to inform teletext receivers which page they should search for when switched on.

The value may be either a three digit magazine and page (`MPP`), or a full magazine, page, and subcode, in the form `MPP:SSSS`. When only a three digit MPP is specified the subcode will be set to 3F7F automatically.

The default initial page number setting is `100:3F7F`