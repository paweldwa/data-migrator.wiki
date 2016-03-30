# Table of Contents
1. [Container Format](#1. Container Format)
  - Single-Part Containers
  - Multi-Part Containers

2. Using the Framework
  - Container Types
  - Extending Container Types
  - Exporting Data (Creating Containers)
  - Importing Data (Extracting Data From Containers)

<br>
# 1. Container Format
This section is important if you want to want to work with [migration containers](#1. Container Format) outside the Data Migrator framework. It provides all neccessary information to properly serialize *migration containers* and how to access their contents.

## Single-Part Containers
The following figure depicts the basic structure of an unparted migration container, which is represented by a single physical file: 

<br>

![single part format](http://s27.postimg.org/i82nwkrkz/single_part_format.png)

<br>

|Header Name| Description |
|:-----------|------------|
| StartHeader | The StartHeader serves as entry point to the container. It provides all necessary information to initiate further processing.|
| ContentHeader | Provides all required information for retrieval and restoration of thecontainer’s contents. It holds the content’s meta data - This is whereall file attributes and directory hierarchies are stored.|
| ApplicationHeader | The ApplicationHeaders are optional. A container may hold an arbitrary number of these, however they always must be located in between the ContentHeader and the body. The ApplicationHeaders are meant to contain additional information which is not directly related to the content, but still required for the proper integration of data into the target system - This is where all account related information are stored. |
| Body | Contains all the binary data to be carried. It does not contain any meta data - This is where all files and versions are stored |

<br>

The *Start*- and *ContentHeader* contain a set of predefined fields, which serve to provide all necessary information to properly process and interpret the container’s content. All implementations of the migration container must strictly comply with these:

|Field Name| Description |
|:-----------|------------|
|MagicNumbers| A fixed byte sequence, positioned at the very beginning of the container.|
|Md5Hash| Contains the the calculated MD5 hash of the entire container file excluding the MagicNumbers and of course the hash itself.|
|ContainerID| A byte sequence uniquely identifying a migration container.|
|PartNumber| The part number of the current container file.|
|Parts| The number of files a container consists of.|
|NextHeaderLength| The length of the subsequent header.|
|ContentLength| The length of the associated content inside the container’s body.|
|ContentOffset| The content’s distance to the body’s start position.|
|OriginalName| The original identifier that was used for the content on the source system.|

<br>

The *MagicNumbers* are used for distinct and quick identification of a container file without being forced to analyse thee entire binary structure. The *Md5Hash* is used to detect corruptions to the container file. The *ContainerID* , *PartNumber* and *Parts* fields are required for parted container files to associate all related parts. This also makes
the container immune to errors based to corrupted file names. The fields *NextHeaderLength*, *ContentLength* and *ContentOffset* are required for (de-)serialization and content allocation. For more information on these please refer to [section 4.3 Serialization of my thesis](https://drive.google.com/open?id=0B_-vg-Ca4cDReUQ5LTZvWk0zemc).

## Multi-Part Containers

![multipart format](http://s8.postimg.org/co6e8ljdx/multipart_format.png)

# 2. Using the Framework
This section provides you all neccessary information to start working with the Data Migrator framework. Containers created by the Data Migrator framework are called *migration containers*. Each of these consists of two logical units: The header-section describing the container’s contents and the body containing the actual migration data.