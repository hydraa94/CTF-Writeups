---
title: picoCTF - Timeline 1
tags:
  - picoCTF
  - digital-forensics
---

# findme
> Category : Forensics
> Difficulty : Medium
> Hints : 
> 1. Create a Sleuthkit MAC timeline!
> 2. Look at recent timestamps
> 3. Pay close attention to timestamps near an anti-forensic action
> 4. Filter only new files by grepping for macb

![image](https://hackmd.io/_uploads/Bk4IONn6Wx.png)

## Description
Can you find the flag in this disk image? Wrap what you find in the picoCTF flag format.
Download the disk image [here](https://challenge-files.picoctf.net/c_plain_mesa/fef9e3937fced503da228c6affaea69ed51d6234ed8fde14a52b573777b869e7/partition4.img.gz).

## Solving Steps
So here we are given compressed image file named partition4.img.gz,
![image](https://hackmd.io/_uploads/Hkr4YV3abl.png)

According to the title and first hint. We gonna dealing with some timeline here.
First we can extract the lists of all files inside and looks for its timeline.
We can use one of Sleuth Kit Tool/Command.
```bash!
fls -r -m "/" partition4.img > body.txt
```
![image](https://hackmd.io/_uploads/r1_0t4h6Wg.png)

After that command being executed, we gonna have a file containing list of files complete with its permission and its file timeline.
We gonna convert that to more readable version of its using `mactime`.

```bash
mactime -b body.txt > timeline.csv
```
![image](https://hackmd.io/_uploads/SkcM1rnpWg.png)

Then when we see the content of the csv file, we can see if the list of files getting more readable now.
![image](https://hackmd.io/_uploads/rJ2P-H2abl.png)

If we see the files from the most recent timeline, we gonna realized that there's some file that have "macb" flags in there.
![image](https://hackmd.io/_uploads/r1O5GS36Zg.png)

According to the last hint provided.
'*Filter only new files by grepping for macb*'
That's really what we must looking for.
So we gonna grep it and look for something suspicious.
![image](https://hackmd.io/_uploads/SJ9LQBn6bg.png)

There's suspicious file there named `etc/chat`.
We will extract that file. I will use FTK imager here, and looks for that file.
![image](https://hackmd.io/_uploads/B1ltNr2aZe.png)

We see that base64 encoded strings. We'll decode that,
![image](https://hackmd.io/_uploads/SJhqVBhT-l.png)

And we got the flag content.

### FLAG : picoCTF{573417h13r_7h4n_7h3_1457_58527bb222}