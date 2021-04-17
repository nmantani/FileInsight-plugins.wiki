In this use case, I created a YARA rule from an executable file of Zebrocy malware that is used by APT28 (also known as Fancy Bear).

First I open the file with FileInsight.

![1.png](images/use-case-4/1.png)

I used Strings plugin to extract unique text strings from the file.

![2.png](images/use-case-4/2.png)

I clicked "OK" button with the following settings.

![3.png](images/use-case-4/3.png)

Text strings were extracted and some hex strings were automatically decoded by enabling "Decode hex / BASE64 encoded text strings" in the plugin setting dialog.

![4.png](images/use-case-4/4.png)

I created the following YARA rule file (newrule.yar) based on the hex strings.

```
rule apt28_zebrocy {
   strings:
      $s1 = "2C20467265653A20" fullword // ", Free: "
      $s2 = "2C20546F74616C3A20" fullword // ", Total:"
      $s3 = "2E646F6378" fullword // ".docx"
      $s4 = "3F69645F6E616D653D" fullword // "?id_name="
      $s5 = "43657274696669636174655265766F636174696F6E" fullword // "CertificateRevocation"
      $s6 = "456E7465722070617373776F726420746F206F70656E2066696C65" fullword // "Enter password to open file"
      $s7 = "4D6963726F736F667420576F7264" fullword // "Microsoft Word"
      $s8 = "50617373776F7264" fullword // "Password"
      $s9 = "6174746163683D" fullword // "attach="
      $s10 = "6669786564" fullword // "fixed"
      $s11 = "72656D6F7465" fullword // "remote"
      $s12 = "737570706F72743D" fullword // "support="
      $s13 = "77696E776F72642E657865202F6E" fullword // "winword.exe /n"

   condition:
      ( uint16(0) == 0x5a4d and all of them )
}
```

I opened the YARA rule file with FileInsight and clicked "New Vertical Tab Group" to show it and the malware file side by side.

![5.png](images/use-case-4/5.png)

![6.png](images/use-case-4/6.png)

I used YARA scan plugin to scan the malware file with the YARA rule.

![7.png](images/use-case-4/7.png)

File to be scanned and YARA rule file can be selected from currently opened files.

![8.png](images/use-case-4/8.png)

Matched strings were shown in the Output tab and bookmarked. All strings in the YARA rule were matched successfully.

![9.png](images/use-case-4/9.png)

FileInsight-plugins can be used for extracting unique text strings and testing newly created YARA rule! 😊

### Hash values of the executable file of Zebrocy malware:
```
MD5: 1bcf064650aef06d83484d991bdf6750
SHA1: fa67e97c52788de5dea0959d455362aa4843eff0
SHA256: 19be1aedc36a6f7d1fcbd9c689757d3d09b7dad7136b4f419a45e6187f54f772
ssdeep: 24576:P7AKkolpDEI+UTUqCg5D5WmQW9Ulg/bdG:PblVfP9+gzA
imphash: e007bab47e80f9d3e219cf9754001187
impfuzzy: 192:HN+xT1rp3s6LcPOQJbuuaxSUvK9tso1XEJe71:UB1t3oPOQ5aq9xb
```
