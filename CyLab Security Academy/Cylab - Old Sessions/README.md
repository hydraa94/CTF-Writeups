---
title: Cylab (picoCTF) - Old Sessions
tags:
  - picoCTF
  - web-exploitation
---
# Cylab (picoCTF) - Old Sessions

> Category: Web Exploitation <br>
> Difficulty: Easy <br>
> Hints:
> - Do you know how to use the web inspector?
> - Where are cookies stored?

![{E0C2101E-BFA1-465F-84AD-951F837713B2}](https://hackmd.io/_uploads/HJKu5Pg_ze.png)

## Description
Proper session timeout controls are critical for securing user accounts. If a user logs in on a public or shared computer but doesn’t explicitly log out (instead simply closing the browser tab), and session expiration dates are misconfigured, the session may remain active indefinitely.

This then allows an attacker using the same browser later to access the user’s account without needing credentials, exploiting the fact that sessions never expire and remain authenticated.
<br>

## Solving Steps
So, first of all we need to launch the instance first. So that the Web Challenge can be accessed.

![{AEF2C9A0-AFEF-4C47-A0C1-62F54DDA7533}](https://hackmd.io/_uploads/rka1ovgOzl.png)

After we launch the instance, the web give us new description to read.

*`Your friend tells you to check out a new social media platform he built a few years ago. Although its still under development, he said the site is almost complete. He also mentioned that he hates constantly logging into sites, and so has made his page that 'once you login, you never have to log-out again'!`*

It's basically the "lore" or backstory of the web itself.
It says that the developer built a new social media, and he tired of logging in again and again into the sites. Thats why he made a social media that let people login for only once, then we can just step into that site again and again without ever logging in again later.

And yeah lets try it by accessing it, first we gonna need to make account first,

![{820C3969-5CAF-460C-B5E3-5B3E5FEA9156}](https://hackmd.io/_uploads/BkQkhwxuMl.png)

Then we'll need to login,

![{B91543DD-0077-4C73-8F4B-78208CF50209}](https://hackmd.io/_uploads/BJMf2Dl_Gg.png)

Here's what we got first after logging in into this website,

![{96725A23-816D-4B7F-BDFE-9BF564351855}](https://hackmd.io/_uploads/SyYEnPedzl.png)

We see some comments from other users(ofc its fake users).
There's 2 interesting comments there.
> 1. User: mary_jones_8992 : Datetime: 2024-2-20 14:50
	Comment: Hey I found a strange page at /sessions
> 2. User: Admin : Datetime: 2023-01-02 07:45
	Comment: Hello world!

It says that there's strange page on the `/sessions` path.
Then there's other comment that belong to Admin user.
That means, there's Admin user in here. And from what the developer said bout that he hates to logging into web over and over again. There's must be session that tied or belong to that Admin user. 
And it could possibly be stored under the `/sessions` path.

We gonna check for it. First we gonna open that `/session` path,

![{B19EE979-578E-4BB7-B431-0D31D32BF018}](https://hackmd.io/_uploads/BJTcpDe_Ge.png)


And yeah, here it is. The Admin session that we're lookin for.
We just need to copy it then paste it into our cookie session, then refresh the page to see what wil happen next. Im using Cookie-Editor web extension for this step, you can use DevTools if u dont install the extension yet,

![image](https://hackmd.io/_uploads/rkGeCPeufl.png)
![image](https://hackmd.io/_uploads/BkrlRvldzl.png)

After that, we gonna save it then refresh the home or index page,

![{F37E53F7-2A50-4ED6-AAFE-54ECFB497A9D}](https://hackmd.io/_uploads/BJ94Rwg_Gl.png)

![{B6F98C57-471D-46F8-B907-53F512CBF0F1}](https://hackmd.io/_uploads/ry7U0vedMx.png)

And yeah, we got the flag.

### FLAG : picoCTF{s3t_s3ss10n_3xp1rat10n5_51c526ab}
