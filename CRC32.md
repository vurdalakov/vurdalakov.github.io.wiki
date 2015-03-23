#### Overview

A C# implementation of CRC32 hash algorithm that is inherited from [System.Security.Cryptography.HashAlgorithm](http://msdn.microsoft.com/en-us/library/system.security.cryptography.hashalgorithm.aspx) class.

#### Source code

* [CRC32Managed class](https://github.com/vurdalakov/crc32/blob/master/src/crc32/Vurdalakov/CRC32Managed.cs)
* [CRC32 class](https://github.com/vurdalakov/crc32/blob/master/src/crc32/Vurdalakov/CRC32.cs)

#### Usage

```
CRC32Managed crc32Managed = new CRC32Managed();

using (Stream stream = new FileStream(fileName, FileMode.Open, FileAccess.Read, FileShare.Read))
{
    crc32Managed.ComputeHash(stream);
}

UInt32 hash = crc32Managed.CRC32Hash;

Console.WriteLine("{0}", hash);
```

#### License

Distributed under the [MIT license](http://opensource.org/licenses/MIT).
