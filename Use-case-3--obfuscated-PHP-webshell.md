In this use case, I analyzed an obfuscated PHP webshell file. Though this file can be deobfuscated by replacing "eval" with "print" and executing it with PHP CLI, I deobfuscated it manually with FileInsight-plugin. 😁

First I opened the file with FileInsight.

![1.png](images/use-case-3/1.png)

The PHP code decodes itself with str_rot13(), strrev(), base64_decode() and gzinflate(), then executes with eval(). I hit Ctrl-H key to switch from text view to hex view (hitting Ctrl-T can switch to text view).

![2.png](images/use-case-3/2.png)

I used ROT13 plugin to decode the argument of str_rot13().

![3.png](images/use-case-3/3.png)

I set amount of rotation to 13 (default) and clicked "OK" button.

![4.png](images/use-case-3/4.png)

The argument was decoded and bookmarked.

![5.png](images/use-case-3/5.png)

I clicked the bookmark (0x35) in Bookmarks tab to select the decoded region.

![6.png](images/use-case-3/6.png)

I used "Reverse order" plugin that is equivalent to strrev().

![7.png](images/use-case-3/7.png)

The selected region was reversed.

![8.png](images/use-case-3/8.png)

I used "Custom base64 decode" plugin to the region. It can also be decoded with built-in base64 decode function of FileInsight (right-click menu -> Decode -> Base64).

![9.png](images/use-case-3/9.png)

Normal base64 table was shown as default setting. I just clicked "OK" button.

![10.png](images/use-case-3/10.png)

The selected region was decoded.

![11.png](images/use-case-3/11.png)

I used "Raw inflate" plugin that is equivalent to gzinflate().

![12.png](images/use-case-3/12.png)

New PHP code appeared by decompression.

![13.png](images/use-case-3/13.png)

I used "Copy to new file" plugin to extract the code to new tab (New file 0).

![14.png](images/use-case-3/14.png)

I used "Custom base64 decode" plugin and "Raw inflate" plugin in a similar fashion.

![15.png](images/use-case-3/15.png)

New PHP code appeared.

![16.png](images/use-case-3/16.png)

I extracted it with "Copy to new file" plugin.

![17.png](images/use-case-3/17.png)

I hit Ctrl-T key to switch to text view. Finally the code of the webshell was deobfuscated and I was able to do further analysis.

![18.png](images/use-case-3/18.png)

FileInsight-plugins has plugins that support many encodings, compression algorithms and crypto algorithms. They are helpful for deobfuscation! 😉

### Hash values of the PHP webshell file:
```
MD5: 5ec224ab2f44f05dde2141f8f5ef6cae
SHA1: 63b4f466fec4bf8fe45d4a509b7e694635a6af5b
SHA256: a9008eeb58dce33b6a0871ba69762954b20cfe1bb67bdc4400523a44abf5110d
ssdeep: 1536:sXWY+aBnDQNoPH+DbPs58ZXoc6q2jzQsXtKu6Yp5Cg5IR:qwOPsPs58CcD263uCg5IR
```
