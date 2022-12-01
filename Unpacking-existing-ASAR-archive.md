To unpack an existing ASAR archive, you need to use [`AsarArchiveUnpacker`](../tree/master/Docs/craftersmine.asar.net.asararchiveunpacker.md) class. It provides methods for extracting all files, or just files you need.

## Creating an unpacker
First, you need to [open an ASAR archive](Opening-and-reading-ASAR-archive) in order to start extracting files from archive. After you opened an ASAR archive, you can create an unpacker and extract files from this archive.

Here is an example of creating unpacker:
```csharp
AsarArchive archive = new AsarArchive("path/to/archive.asar");
AsarArchiveUnpacker unpacker = new AsarArchiveUnpacker(archive);
```

Unpacker class has two events that can be occurred when [unpacking whole archive](#Unpacking-whole-archive).

### [`StatusChanged`](../tree/master/Docs/craftersmine.asar.net.asararchiveunpacker.md#statuschanged) event


## Extract one file