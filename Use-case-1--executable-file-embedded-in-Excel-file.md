In this use case, I analyzed a malicious Excel file with embedded executable file. This Excel files exploits an old Microsoft Office vulnerability (CVE-2012-0158) and did not work on dynamic analysis in my analysis environment. So I tried to extract embedded malware executable file with FileInsight to analyze it.

First I opened the file with FileInsight.

![1.png](images/use-case-1/1.png)

I used "File type" plugin to check its file type.

![2.png](images/use-case-1/2.png)

Its file type was detected as "File type of the whole file: Composite Document File V2 Document, Little Endian, Os: Windows, Version 5.1, Code page: 936".

![3.png](images/use-case-1/3.png)

Its end of file is filled with 0x89 (it should be 0x00) and it looked suspicious.

![4.png](images/use-case-1/4.png)

I used "Byte histgram" plugin to check byte frequency.

![5.png](images/use-case-1/5.png)

![6.png](images/use-case-1/6.png)

0x89 was most frequently appeared in the file. So I assumed that a malware executable file was embedded into the file and its content was XORed with 0x89.

![7.png](images/use-case-1/7.png)

For such case, XOR text search can be used.

![8.png](images/use-case-1/8.png)

Windows executable files usually contain text string "This program cannot be run in DOS mode." So I entered "This program" as search keyword.

![9.png](images/use-case-1/9.png)

There were two search hits. "XOR key: 0x89 -> ROL bit: 5" means that I should XOR with 0x89, then rotate left five bits to decode embedded executable files.

![10.png](images/use-case-1/10.png)

I hit Ctrl-A key to select the whole file. Then I clicked decode tab in the left pane, set method to Xor and key to 0x89 and clicked decode button.

![11.png](images/use-case-1/11.png)

Next I set method to "Rotate left" and key to 5 and clicked decode button.

![12.png](images/use-case-1/12.png)

The file content was decoded like this.

![13.png](images/use-case-1/13.png)

The search hits were bookmarked. I jumped a search hit by clicking a bookmark in the left pane. I was able to see the text string "This program cannot be run in DOS mode.". It seemed that malware executable files were decoded successfully.

![14.png](images/use-case-1/14.png)

I used "Find PE file" to extract the malware executable files. This plugin can search Windows executable files and bookmark them based on PE header information.

![15.png](images/use-case-1/15.png)

Two 32bit executable files were found and bookmarked. Actually the second executable file (offset 0x2f53e) was embbedded into the first executable file (offset 0x234ce).

![16.png](images/use-case-1/16.png)

I clicked the bookmark of the first executable file (offset 0x234ce) to select its region, then I used "Copy to new file" plugin to extract the region as new file.

![17.png](images/use-case-1/17.png)

The extracted region was copied to the new tab "New file 0". I used "Hash values" plugin to calculate hash values.

![18.png](images/use-case-1/18.png)

Calculated hash values were as follows.

![19.png](images/use-case-1/19.png)

I used "Send to" plugin to open the extracted executable file with other analysis tool.

![20.png](images/use-case-1/20.png)

I selected IDA free to open the file for further analysis.

![21.png](images/use-case-1/21.png)

![22.png](images/use-case-1/22.png)

FileInsight-plugin can be used to decode and extract embedded malware executable file like this. 😉

### Hash values of the Excel file:
```
MD5: 6bb32ce95fbfaadad19212080ed0268b
SHA1: 9bb5442c6778d4ab5716e118bcca558ee46d0ac4
SHA256: ceb0af188c5c1f1fc60c8446ea3cb5fa6d3d6c6b1f173e1161434afc7e3474a3
ssdeep: 6144:dbL6vr7ZtpxBbi636Ls0b64/gbhwD/nv/LMezJUJwf:dbL6zdPxBb56LPzoa7nHLMezJUJG
```
