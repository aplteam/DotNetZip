# DotNetZip


## Overview

The `DotNetZip` class allows one to zip and unzip files with .NET on all major platforms: Windows, Linux and Mac OS.

Under Windows it works with both .NET (formerly .NET Core) and the .NET Framework. On Linux and Mac OS .NET is required.

**Note:** `DotNetZip` releases are published as [Tatin](https://tatin.dev "Link to the principal Tatin Registry") packages, see there.

## Requirements

* Dyalog APL 18.2 or later on all platforms.
* .NET, in the version your version of Dyalog requires; see Dyalog's documentation. Under Windows the .NET Framework will do as well.

Whether Dyalog uses .NET or the .NET Framework under Windows is determined by the configuration parameter `DYALOG_NETCORE`: a 1 stands for .NET.

When .NET is not available, `DotNetZip` signals an error (11) with a message that gives the reason.

Look at [ZipArchive](https://github.com/aplteam/ZipArchive) for a ZIP tool that does not require .NET on non-Windows platforms.

## Using shared methods

There are three shared methods available:

* `ZipFolder` 
* `UnzipTo`
* `ListZipContents`

```
      'C:\Temp\Foo' DotNetZip.ZipFolder 'C:\Temp\MyZip'
      'C:\Temp\MyZip.zip' DotNetZip.UnzipTo 'C:\Temp\Bar'
      DotNetZip.ListZipContents 'C:\Temp\MyZip.zip'
```

* `ZipFolder` adds the extension `.zip` if there is none, and returns the full name of the ZIP file. It signals an error (22) when the ZIP file already exists.
* `UnzipTo` creates the target folder if necessary. It signals an error when one of the files already exists there.
* `ListZipContents` signals an error (22) when the ZIP file does not exist.

Empty folders are ignored by `ZipFolder`.

Note that when you pass a path like `C:\Temp\Foo` to `ZipFolder` and that folder contains:

```
readme.txt
sub/foo.dll
```

then the files in the ZIP carry only the names `readme.txt` and `sub/foo.dll` rather than the full path.


## Using instance methods

First you need to create an instance. The constructor requires the name of the ZIP file to be created (if it does not exist yet) or, in case it already exists, opened:

```
 myZip←⎕NEW DotNetZip(,⊂'C:\Temp\MyZip')
```

If you want to replace an existing ZIP file, pass a 1 as the second argument ("overwrite"). It defaults to 0:

```
 myZip←⎕NEW DotNetZip('C:\Temp\MyZip' 1)
```

The read-only property `filename` returns the full name of the ZIP file.

The instance offers these methods:

```
Add             
Delete          
Dispose 
ExtractTo
List            
```


### Processing one or more files

`Add` accepts one or multiple names of files and folders. A folder is added with everything in it, except empty folders. A file that is already in the ZIP file is replaced.

`ExtractTo` accepts one or multiple names of files and folders as well. It returns a 1 for every name that was found in the ZIP file and a 0 for any other. An error is signalled when a file already exists in the target folder, or when it would end up outside the target folder.

`Delete` accepts one or multiple filenames, but not the names of folders. Names that are not in the ZIP file are ignored.

Call `Dispose` when you are done: until then the ZIP file is locked.


### Relative versus absolute paths with instances

If you want to save these files:

```
foo/readme.txt
foo/sub/foo.dll
```

with an instance of `DotNetZip` then there are two different scenarios:

#### Relative to the current directory

When the folder `foo` lives in your current directory then, assuming that your instance of `DotNetZip` is named `myZip`, you can just specify:

```
      myZip.Add 'foo/readme.txt' 'foo/sub/foo.dll'
```

#### Use an absolute path and preserve it

When the folder `foo` lives in `/tmp/MyStuff/` then you could use this:

```
      myZip.Add '/tmp/MyStuff/foo/readme.txt' 
      myZip.Add '/tmp/MyStuff/foo/sub/foo.dll'
```

The disadvantage is that the full path is preserved in the ZIP file. What happens when you unzip such a file depends on the platform and the version of .NET: the files may end up in a sub-folder that reflects the original path, or the operation may fail.


### Specifying a parent folder

To get around this you can specify a parent folder as left argument, and specify on the right everything that should be preserved, `foo/` in our case:

```
      '/tmp/MyStuff/' myZip.Add 'foo/readme.txt' 
      '/tmp/MyStuff/' myZip.Add 'foo/sub/foo.dll'
```

Note that it does not matter whether the left argument carries a trailing separator or not, and that it does not matter whether the right argument(s) carry a leading separator or not: `DotNetZip` will work that out.
