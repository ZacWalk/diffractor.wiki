Metadata is information related to a media file. It may be embedded into the file or contained in a separate associated file.

Diffractor can add or update metadata such as tags, rating, description, or location. It can also understand metadata added by a camera. Diffractor has a database to cache these values for faster searching. However, the values are primarily stored in metadata to allow compatibility with other programs.

### Where is metadata stored?

Jpeg, Tiff, Png, and Gif files have internal EXIF, IPTC, and XMP metadata extensions. Raw photos have a separate XMP file similar to Adobe products. MOV, MP4, and MP3 files have standard tags and also include an XMP block. MKV files contain an XMP block, this is not very standard and we plan to support Matroska tags in a future version. AVI files contain an XMP block.

For advanced users, the table below describes the specific metadata fields read or updated by Diffractor: