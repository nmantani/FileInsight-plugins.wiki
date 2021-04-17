In this use case, I analyzed a malicious RTF file with embedded executable file. This RTF files exploits an old Microsoft Office vulnerability (CVE-2012-0158) and did not work on dynamic analysis in my analysis environment. So I tried to extract embedded malware executable file with FileInsight to analyze it.

First I opened the file with FileInsight.

![1.png](images/use-case-2/1.png)

While scrolling down, I found that suspicious binary data was embedded from offset 0x2200.

![2.png](images/use-case-2/2.png)

There was sequence of bytes from 0x00 to 0xff at the end of the file. So I assumed that a malware executable file was embedded into the file and its content was XORed while incrementing XOR key (rolling XOR).

![3.png](images/use-case-2/3.png)

I used "Byte histgram" plugin to check byte frequency.

![4.png](images/use-case-2/4.png)

0x30 and 0x46 were frequently appeared in this file.

![5.png](images/use-case-2/5.png)

![6.png](images/use-case-2/6.png)

"Guess multibyte XOR keys" plugin can be used to defeat rolling XOR. This plugin guesses XOR keys based on revealed XOR keys (XORed with 0x00 of original file).

![7.png](images/use-case-2/7.png)

Guessed XOR key were shown as follows and the first XOR key can decode embedded 32 bit Windows DLL file and OLE2 Compound Document (old Microsoft Office document format).

![8.png](images/use-case-2/8.png)

And found files were bookmarked.

![9.png](images/use-case-2/9.png)

I hit Ctrl-A to select the whole file, copied the XOR key and pasted it to the Decode tab in the left pane. Then I clicked the Decode buttion.

![10.png](images/use-case-2/10.png)

![11.png](images/use-case-2/11.png)

The whole file content was decoded. I jumped to the first embedded file at offset 0x2233 by clicking a bookmark in the left pane. The embedded Windows DLL file was successfully decoded.

![12.png](images/use-case-2/12.png)

I clicked the bookmark of the DLL file to select its region, then I used "Copy to new file" plugin to extract the region as new file.

![13.png](images/use-case-2/13.png)

![14.png](images/use-case-2/14.png)

I used "File type" plugin to confirm its file type.

![15.png](images/use-case-2/15.png)

The plugin showed its file type as "PE32 executable (DLL) (GUI) Intel 80386, for MS Windows".

![16.png](images/use-case-2/16.png)

I used "Hash values" plugin to calculate hash values of the DLL file.

![17.png](images/use-case-2/17.png)

![18.png](images/use-case-2/18.png)

I saved the DLL file and I was able to proceed further analysis. You can defeat rolling XOR with FileInsight-plugins! 😁

### Hash values of the RTF file:
```
MD5: 61be158fb2e20fbf5437e0deec6307aa
SHA1: bbb857110cc9dcf374be331bf4c2ff921e0c2469
SHA256: 7eb1defca13801b8afb0674305f4292aa9f2f80f295f8c7ff135d887ad477b64
ssdeep: 12288:+B5J48HGSbr00IENexEZzpJ9qTOuM5MNDoYnE:9kGr0IExzpJ9qO15MGYnE
```
