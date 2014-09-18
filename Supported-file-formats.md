RODA supports any file format, but only has rules and tools to automatically convert formats into preservation formats (normalization) to a limited set of file formats and object classes. New tools can easily be installed in RODA and new rules for file format normalization can be defined in the [normalization.properties](https://github.com/keeps/roda/blob/master/roda-installer/src/main/resources/files/core/config/plugins/normalization.properties) file. The default preservation formats and the default formats that can be normalized on ingest are defined below.

Each class of objects has a preservation format, defined on the first section below. There are a list of file formats which belong to each class of objects, this relationship is defined on the second section below. To know which preservation format a ingested format is normalized to, find your ingested format on the second section on the first section.

## Default mapping of ingested formats into object classes

| *Class* | *Format* | *Identification (MIME and PRONOM)* | *Extensions* |
|---------|----------|-------------|--------------|--------------|
| Text | PDF | application/pdf<br>fmt/14, fmt/15, fmt/16, fmt/17, fmt/18, fmt/19, fmt/20, fmt/276, fmt/95, fmt/354, fmt/476, fmt/477, fmt/478, fmt/479, fmt/480, fmt/481, fmt/493, fmt/144, fmt/145, fmt/146, fmt/147, fmt/148, fmt/157, fmt/488, fmt/489, fmt/490, fmt/491 | .pdf |
| Text | Microsoft Word | application/msword<br>fmt/40, fmt/609, fmt/39, x-fmt/2, x-fmt/129, x-fmt/273, x-fmt/274, x-fmt/275, x-fmt/276, fmt/37, fmt/38 | .doc |
| Text | Microsoft Word Open XML document | application/vnd.openxmlformats-officedocument.wordprocessingml.document<br>fmt/412 | .docx |
| Text | Open Office Text | application/vnd.oasis.opendocument.text<br>x-fmt/3, fmt/136, fmt/290, fmt/291 | .odt |
| Text | Rich Text Format | application/rtf<br>fmt/355, fmt/45, fmt/50, fmt/52 ,fmt/53 | .rtf |
| Text | Plain Text | text/plain<br>x-fmt/111 | .txt |
| Presentation | Microsoft Powerpoint | application/vnd.ms-powerpoint<br>x-fmt/88, fmt/125, fmt/126, fmt/181 | .ppt |
| Presentation | Microsoft Powerpoint Open XML document | application/vnd.openxmlformats-officedocument.presentationml.presentation<br/>fmt/215 | .pptx |
| Presentation | Open Office Presentation | application/vnd.oasis.opendocument.presentation<br> fmt/138, fmt/292, fmt/293 | .odp |
| Spreadsheet | Microsoft Excel | application/vnd.ms-excel<br>fmt/55, fmt/56, fmt/57, fmt/59, fmt/61, fmt/62 | .xls |
| Spreadsheet | Microsoft Excel Open XML document | application/vnd.openxmlformats-officedocument.spreadsheetml<br>fmt/214 | .xlsx |
| Spreadsheet | Open Office Spreadsheet | application/ vnd.oasis.opendocument.spreadsheet<br>fmt/137, fmt/294, fmt/295 | .ods |
| Image | TIFF | image/tiff<br>fmt/152, x-fmt/399, x-fmt/388, x-fmt/387, fmt/155, fmt/353, fmt/154, fmt/153, fmt/156 | .tiff .tif |
| Image | JPEG | image/jpeg<br>fmt/41, fmt/42, x-fmt/398, x-fmt/390, x-fmt/391, fmt/43, fmt/44, fmt/112 | .jpeg .jpg |
| Image | PNG | image/png<br>fmt/11,fmt/12,fmt/13 | .png |
| Image | BMP | image/bmp<br>x-fmt/270,fmt/115,fmt/118,fmt/119,fmt/114,fmt/116,fmt/117 | .bmp |
| Image | GIF | image/gif<br>fmt/3, fmt/4 | .gif |
| Image | ICO | image/ico<br>x-fmt/418 | .ico |
| Image | XPM | image/xpm<br>x-fmt/208 | .xpm |
| Image | TGA | image/tga<br>fmt/402,x-fmt/367 | .tga |
| Database<sup>1</sup> | DBML | application/dbml | .xml |
| Database<sup>1</sup> | DBML+FILES | application/dbml+octet-stream | .xml .bin |
| Audio | Wave | audio/wav | .wav |
| Audio | MP3 | audio/mpeg | .mp3 |
| Audio | MP4 | audio/mp4 | .mp4 |
| Audio | Flac | audio/flac | .flac |
| Audio | AIFF | audio/aiff | .aif .aiff |
| Audio | Ogg Vorbis | audio/ogg | .ogg |
| Audio | Windows Media Audio | audio/x-ms-wma | .wma |
| Video | Mpeg 1 | video/mpeg | .mpg .mpeg |
| Video | Mpeg 2 | video/mpeg2 | .vob .mpv2 mp2v |
| Video | Mpeg 4 | video/mp4 | .mp4 |
| Video | Audio Video Interlave | video/avi | .avi |
| Video | Windows Media Video | video/x-ms-wmv | .wmv |
| Video | Quicktime | video/quicktime | .mov .qt |
| Vector Graphics | Adobe Illustrator | application/illustrator<br>x-fmt/20, fmt/419, fmt/420, fmt/422, fmt/423, fmt/557, fmt/558, fmt/559, fmt/560, fmt/561, fmt/562, fmt/563, fmt/564, fmt/565 | .ai |
| Vector Graphics | CorelDraw | application/coreldraw<br>fmt/467, fmt/466, fmt/465, fmt/464, fmt/427, fmt/428, fmt/429, fmt/430, x-fmt/291, x-fmt/292, x-fmt/374, x-fmt/375, x-fmt/378, x-fmt/379, x-fmt/29 | .cdr |
| Vector Graphics | Autocad image | image/vnd.dwg<br>fmt/30, fmt/31, fmt/32, fmt/33, fmt/34, fmt/35, fmt/36, fmt/434, x-fmt/455, fmt/21, fmt/22, fmt/23, fmt/24, fmt/25, fmt/26, fmt/27, fmt/28, fmt/29, fmt/531 | .dwg |  
| Email | EML | message/rfc822<br>fmt/278 | .eml |
| Email | Microsoft Outlook email | application/vnd.ms-outlook<br>x-fmt/430, x-fmt/431 | .msg |

## Default preservation formats for each object class

| *Class* | *Format* | *MIME Type* | *Extensions* | *Description* |
|---------|----------|-------------|--------------|---------------|
| Text    | PDF/A | application/pdf or text/plain<sup>2</sup> | .pdf | PDF for archiving|
| Presentation | PDF/A | application/pdf | .pdf | PDF for archiving|
| Spreadsheet | PDF/A | application/pdf | .pdf | PDF for archiving|
| Image | METS+TIFF | image/mets+tiff | .xml .tiff | METS XML file with the structure and uncompressed TIFF images |
| Database | DBML | application/dbml or application/dbml+octet-stream | .xml .bin | A DBML XML with all the database structure and data. If BLOBs exists, they are extracted to a file and added as octet streams |
| Audio | Wave | audio/wav | .wav | Wave audio format |
| Video | MPEG-2 | video/mpeg2 | .mpeg .mpg |MPEG 2 video format, with DVD internal structure |

<sup>1</sup> _In RODA-in a JDBC is used to connect to the DBMS and import a database to DBML. Supported DBMS are: SQL Server, MySQL, PostgreSQL, Microsoft Access and Generic ODBC_

<sup>2</sup> _Only if original format is also text/plain_