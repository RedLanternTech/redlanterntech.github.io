---
layout: post
title: Practical Vulnerability Management
---

# Building a Home Lab For Vulnerability Testing

s what normally happens after going to GrrCon, I get inspired to do some crazy project. Now the last year I have spent it in Microsoft Azure Land due to work obligations. While it hasn't been a waste (I did learn a lot), I needed something to take my mind off stuff. Recently I've been thinking about vulnerability management (again, Grrcon is inspiring) and I picked up [this fun book](https://www.amazon.com/dp/1593279884?ref=ppx_yo2ov_dt_b_fed_asin_title).

Now I have gone through the vulnerability items on TryHackMe and Hack the Box, but considering I now have a system with enough ram to go crazy on virtual machines, thought I would build my own small lab to try out the concepts in this book, along with a few other sources on the topic. The book doesn't really have you setup targets, so I added in an Active Directory Server and Metasploitable 2 to give it something to chew on.

# What Is The End Result

By the end of this, I should have 4 virtual machines.

- 1 Attack box similar the book
- 1 System Running Windows Server 2022 with Active Directory.
- 1 System running Windows 11
- 1 System running Ubuntu with Samba  

I'm not going to go through step by step as to how I set this up, I will go through the concept and thinking behind each piece and give my take on the setup. I took inspiration for it from [this book](https://nostarch.com/metasploit-2nd-edition).

## The Initial Environment

For this one, I decided to use Oracle VirtualBox. While I could use Boxes or KVM I wanted to give Oracle VirtualBox another shot. It is well liked, works on many platforms, and simple to use. I wanted to keep the Windows and Metasploitable boxes off my main network and cut them off. To set this up, under the Network Tab, I created a Host-Only Network with a network of 192.168.56.1/24. The Kali box will have a second network card with Internet Access so they can stay updated. The Windows box will stay isolated.  
One thing to make note: don't set a gateway on the Host-Only network or you may have some issues.

I did give all my boxes static IP's on the host network so they are easy to find:

- Windows Domain Controller - 192.168.56.10
- Windows 11 - 192.168.56.20
- Ubuntu - 192.168.56.30
- Metasploitable 2 - 192.168.56.40
- Attack Box - 192.168.56.50

Another thing to keep in note: make sure to allow Promiscuous Mode when adding the interfaces to the virtual machines. Only do this to the Host-Only Network.

## The lab

The book does not really give you a lab to scan. So what I wanted to do was build something that would give it some decent targets. I wanted to build something similar to Metasploitable 3 as detailed in the book *Metasploit: The Penetration Tester's Guide*, but with a more modern setup with Windows, SQL, and Ubuntu. What I ended up doing was slopcodding a few scripts based on this installation.
  
For the Ubuntu box, I created scripts that would be helpful in the future if I ever wanted to set up a Samba share. It sort of worked on testing but at some point didn't want to play nice. I'll leave it up just to poke around with.

## OpenVAS/CVE-Search/nmap/Metasploit

For the record, I'd like to say getting OpenVAS to work on anything is an adventure. At one point, I had it working on Kali, then they did an update that broke it. Then I had gotten it going on Ubuntu 24.04 and then I proceeded to break it. Ultimately, Kali got it's act together and I was able to get it going doing the following commands:

```
sudo apt install redis
sudo apt install gsad gvm
sudo gvm-setup
sudo gvm-check-setup
```

Keep in mind, the web site should be `https://127.0.0.1:9392` Honestly building the environment was easier and less time-consuming

For cve-search, you have to do it in an venv environment or Kali will throw fits.  Commands I used to get it all going:

```
sudo apt install mongodb jq
sudo systemctl enable --now mongodb
git clone https://github.com/cve-search/cve-search
cd cve-search
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
./sbin/db_updater.py -f # It took me > 8 hours to run on my somewhat beefy virtual machine
```

Before you start using it the next time, make sure to run `source venv/bin/activate`. To test it, I ran the search from the book and sat in amazement when it loaded.

Metasploit and nmap are already part of Kali so no installation needed there. Since I was working chapter 7, I also took the time to update the `update-vm-tools.sh`. I don't intend on having this automatically run but it would be nice to have it just run when needed. I won't share it to give some mystery, but it wasn't too much. One thing I will say is just set the gvm update commands to run with sudo and it should be fine.  Also, be warned, it takes a bit to run.
Until next time everyone!

Until next time everyone.

