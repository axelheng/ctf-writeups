# Hack The Box --- Three-Host Internal Network Lab

> **Status:** Completed three hosts (per lab notes)\
> **Environment:** Kali Linux (ARM64, VirtualBox), HTB Foothold PC,
> internal `172.16.1.0/23` network\
> **Scope:** Authorized Hack The Box training environment only\
> **Note:** This is a reconstructed learning journal based on my notes
> and troubleshooting conversations, not a complete command-by-command
> exploitation record. Some findings were explored without confirming
> exploitation.

## Overview

This lab taught me how to move from service enumeration to forming
vulnerability hypotheses, how to reach internal web applications through
a foothold, and how to distinguish an exploit script from its payload
and resulting shell.

The three internal hosts I worked with were:

  -----------------------------------------------------------------------
  Host                    Observed services       Main learning point
  ----------------------- ----------------------- -----------------------
  `172.16.1.11`           Apache Tomcat 10 on TCP Authenticated Tomcat
                          8080                    Manager, WAR/JSP
                                                  structure

  `172.16.1.12`           Apache HTTP Server      Blog virtual host and
                          2.4.41 on TCP 80        SSH port forwarding; a
                                                  PHP web shell was
                                                  identified in a related
                                                  exploit investigation

  `172.16.1.13`           IIS 10 / ASP.NET on TCP Upload-page
                          80, SMB on TCP 445,     enumeration, MS17-010
                          RPC/NetBIOS             hypothesis, Metasploit
                                                  module differences
  -----------------------------------------------------------------------

**Additional application:** `status.inlanefreight.local` exposed an
IIS/ASP.NET configuration-import form accepting ZIP or TAR.GZ archives.
I investigated its upload surface but did not establish its precise
vulnerability in these notes.

> The notes do not conclusively tie the `50064.rb` PHP-shell finding to
> a specific IP. I have therefore kept it as a separate finding rather
> than assigning it to a host without evidence.

## 1. Environment and access issues

### Burp Suite on ARM64 Kali

My initial Burp Suite installation launched, but its built-in browser
would not start. I later tried the official Linux installer and
encountered:

``` text
Exec format error
```

Running `uname -a` showed `aarch64`, while the downloaded installer
bundled an incompatible Java runtime.

**Lesson learned:** Always check architecture before installing binary
software:

``` bash
uname -m
```

The Kali-packaged application and a separate browser/proxy setup can be
more practical when the vendor's bundled browser or runtime is
incompatible.

### RDP versus SSH connectivity

RDP to the HTB Foothold PC was slow, so I wanted to use SSH. Early SSH
attempts returned both `Connection refused` and `No route to host` at
different addresses.

I learned that:

-   Starting SSH on my local Kali machine does not start it on the
    remote foothold.
-   A successful RDP connection does not prove that TCP 22 is
    accessible.
-   Ping uses ICMP; RDP and SSH use different TCP ports.
-   HTB machine IPs can change between lab instances.
-   I should check the target IP, service status, and route separately.

Useful diagnostic commands:

``` bash
ip -br addr
ip route get <target-ip>
ss -tlnp
nc -nvz -w 5 <target-ip> <port>
```

### Reading the foothold network interfaces

The foothold had two important addresses:

``` text
ens192: 10.129.3.66
ens224: 172.16.1.5
```

The first was HTB-facing; the second was on the internal network. I
learned that a server generally sees the source address selected for the
connection, not necessarily my laptop's IP.

For a specific destination, `ip route get <destination>` helps reveal
the outgoing interface and selected source address.

## 2. Reaching internal websites from my own browser

The foothold could reach internal servers that my local Kali browser
could not access directly. Instead of struggling with slow RDP, I used
SSH local forwarding.

The general syntax is:

``` bash
ssh -N -L 127.0.0.1:<local-port>:<internal-ip>:<remote-port> user@<foothold-ip>
```

For example, the internal blog on `172.16.1.12:80` could be exposed
through a local port.

I initially confused **network forwarding** with **virtual-host
selection**:

-   The SSH tunnel determines where the TCP connection goes.
-   The HTTP `Host` header determines which name-based website the
    server serves.
-   A browser connecting to `127.0.0.1` may show a default site if the
    expected hostname is missing.
-   Reusing a local port already occupied by an older tunnel can send me
    to the wrong application.

**Lesson learned:** When a browser shows the wrong page, first verify
the local port listener and HTTP response, then check the Host header.
Don't assume the tunnel is broken.

## 3. Host: 172.16.1.11 --- Tomcat Manager and WAR files

I identified a Tomcat service at:

``` text
http://172.16.1.11:8080/
```

The Manager endpoint initially returned HTTP 401. The lab supplied
credentials, and authenticated requests returned HTTP 200. This
confirmed access to the Manager page, **not automatically permission to
perform every deployment operation**.

### Why JSP?

I initially thought detecting Tomcat proved the website was written in
JSP. That was incorrect.

Tomcat is a Java web application server that **supports** JSP and Java
Servlets. JSP is therefore a compatible technology, but identifying
Tomcat alone does not prove that an existing application uses JSP.

### Why a WAR file?

Tomcat Manager deploys Java web applications packaged as WAR archives. A
WAR is ZIP-compatible and preserves internal directories.

The walkthrough I studied used a structure like:

``` text
cmd.war
└── warfiles/
    └── cmd.jsp
```

This explains why the application context path and the internal file
path are different. A 404 at an application root does not prove that
every file inside the deployed application is missing.

### What went wrong

**1. I assumed changing a JSP automatically changed the WAR.**

It doesn't. The source file and the archive are separate artifacts. My
timestamps showed the JSP had been modified in December 2026 while the
existing WAR carried an older modification timestamp.

Useful archive-inspection commands:

``` bash
stat application.war
unzip -l application.war
```

**2. I encountered HTTP 403 in Tomcat Manager.**

A 403 after a form submission can relate to session/CSRF protection,
Manager roles, or access restrictions. A prior HTTP 200 on the main page
does not guarantee a later administrative request will succeed.

**3. I encountered HTTP 500 from JSP compilation.**

The server reported a missing Java statement terminator and showed that
it had reached the JSP compiler. I learned to distinguish:

-   `404`: requested resource not found;
-   `403`: request forbidden;
-   `500`: server-side failure, potentially including compilation
    errors.

**Lesson learned:** Troubleshoot deployment, URL mapping, access
controls, and application syntax as separate layers.

## 4. Host: 172.16.1.12 --- Apache blog and web-shell terminology

An Nmap scan showed:

``` text
80/tcp open http Apache httpd 2.4.41 (Ubuntu)
```

The host was associated with `blog.inlanefreight.local`. Accessing it
through my local browser required attention to the virtual hostname and
the SSH tunnel.

In a related exercise involving `50064.rb`, I ultimately identified an
uploaded shell written in **PHP** by examining the uploaded file at its
storage location.

That clarified three concepts:

  -----------------------------------------------------------------------
  Term                                Meaning in this exercise
  ----------------------------------- -----------------------------------
  Exploit script                      The Ruby `.rb` program that
                                      exercises a vulnerability

  Payload                             Code/data delivered through the
                                      vulnerable behavior

  Web shell                           A server-side command interface; in
                                      this case PHP
  -----------------------------------------------------------------------

**Lesson learned:** The language of the exploit script does not
determine the language of the payload. A Ruby exploit can deliver a PHP
file.

The exact upload path, vulnerability mechanics, and flag value were not
retained in these notes.

## 5. Host: 172.16.1.13 --- IIS, upload page, and SMB

A full TCP scan showed:

``` text
80/tcp  open  http
135/tcp open  msrpc
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds
```

### IIS directory listing

A request to the web root returned a directory listing containing:

``` text
aspnet_client/
upload.aspx
upload.aspx.cs
uploads/
web.config
```

The server advertised IIS 10 and ASP.NET. The upload page itself
returned HTTP 200 and exposed a multipart form with `FileUpload1`,
`btnUpload`, and ASP.NET Web Forms hidden fields.

A request for `upload.aspx.cs` returned 404. That did **not** establish
that the source file was absent: IIS/ASP.NET may block direct access to
source-code resources.

**Lesson learned:** Filenames and extensions provide useful hypotheses,
but they do not prove that an upload is exploitable or that code is
downloadable.

### EternalBlue clue

The lab hint referenced a well-known 2017 exploit that made
administrators feel "Blue." Together with open SMB port 445, this
strongly suggested **EternalBlue / MS17-010**.

However, an open port 445 alone is not proof of vulnerability.

### Metasploit module confusion

Searching for EternalBlue produced several modules:

  --------------------------------------------------------------------------------
  Module                                       Role
  -------------------------------------------- -----------------------------------
  `exploit/windows/smb/ms17_010_eternalblue`   EternalBlue exploitation module

  `exploit/windows/smb/ms17_010_psexec`        Related MS17-010 exploitation
                                               techniques

  `auxiliary/admin/smb/ms17_010_command`       Command-oriented administrative
                                               module

  `auxiliary/scanner/smb/smb_ms17_010`         Vulnerability detection

  `exploit/windows/smb/smb_doublepulsar_rce`   DOUBLEPULSAR-related module
  --------------------------------------------------------------------------------

I initially selected a module by its search-result number without
understanding its behavior. Later I learned that the command-oriented
auxiliary module does not automatically provide an interactive
Meterpreter shell.

The module reported a Windows Server 2016 Standard build 14393 target
and a successful privileged operation, but returned no output for the
command I attempted. I should not treat "command completed successfully"
as proof that the requested output was obtained.

**Lesson learned:** Read module descriptions, supported targets,
options, and expected results before selecting one. Search-result
indices are temporary shortcuts, not module identities.

## 6. Shells versus programming languages

One of my biggest sources of confusion was switching between command
environments.

  -----------------------------------------------------------------------
  Prompt / context                    What commands belong there
  ----------------------------------- -----------------------------------
  Kali terminal                       Linux shell commands

  Windows CMD                         Windows commands such as `hostname`

  PowerShell                          PowerShell cmdlets

  `msf6 >`                            Metasploit configuration/module
                                      commands

  `meterpreter >`                     Meterpreter commands

  PHP/JSP/ASPX file                   Server-side application code, not
                                      an interactive terminal by itself
  -----------------------------------------------------------------------

I mistakenly expected `sysinfo` to work as a native Windows command. It
is a Meterpreter command; `hostname` is a native command available in
Windows.

**My new rule:** Before typing a command, ask **"What interpreter will
execute this?"** A command configured in Metasploit may ultimately be
passed to a Windows command interpreter, which has different syntax from
Meterpreter.

## 7. What went wrong --- quick retrospective

  -----------------------------------------------------------------------
  Mistake                 Why it happened         What I'll do
                                                  differently
  ----------------------- ----------------------- -----------------------
  Downloaded incompatible Didn't check ARM64      Check `uname -m` and
  Burp installer          architecture            supported builds first

  Mixed up local Kali and Lost track of which     Label terminals by host
  HTB foothold            terminal I was in       and role

  Treated ping failure as Confused ICMP with TCP  Test the actual service
  total network failure   connectivity            port and route

  Opened a default vhost  Tunnel worked but       Verify Host header and
                          hostname didn't match   local port mapping

  Assumed Tomcat meant    Confused compatibility  Distinguish supported
  the site was JSP        with evidence           technology from
                                                  observed source

  Assumed JSP edits       Confused source files   Inspect build outputs
  updated WAR             with built artifacts    and archive structure

  Interpreted 403/404/500 Didn't separate HTTP    Use status codes and
  interchangeably         failure categories      server messages as
                                                  clues

  Chose a Metasploit      Didn't read module      Use `info`,
  module by number        purpose                 `show options`, and
                                                  explicit module names

  Mixed up `sysinfo` and  Confused Meterpreter    Identify the executing
  `hostname`              with Windows CMD        interpreter first
  -----------------------------------------------------------------------

## 8. Practical checklist for future labs

-   [ ] Record the target IP, hostname, and whether it can change.
-   [ ] Identify which machine each terminal is connected to.
-   [ ] Check routes and actual TCP services, not only ping.
-   [ ] Record HTTP response headers and important paths.
-   [ ] Distinguish virtual-host issues from tunnel issues.
-   [ ] Treat server technology as a clue, not proof of vulnerability.
-   [ ] Inspect archive structures before making assumptions about URLs.
-   [ ] Read Metasploit module descriptions before selecting modules.
-   [ ] Record exact error messages and what they establish.
-   [ ] Keep confirmed findings separate from hypotheses.
-   [ ] Save reproducible evidence, while excluding credentials, tokens,
    and unnecessary sensitive data.

## 9. Final reflections

This lab was less about memorizing a single exploit and more about
understanding the layers involved:

**network access → service discovery → application identification →
vulnerability hypothesis → validation → interpreting results.**

The most valuable lesson was learning to slow down at the *reasoning*
stage: understand which machine, protocol, interpreter, application
path, and tool capability I am dealing with before choosing the next
action.

### Future improvements

For my next write-up, I want to capture exact command output and
timestamps as I go, include a simple network diagram, document which
tests failed, and clearly identify the evidence supporting each
conclusion.

------------------------------------------------------------------------

*Written from personal HTB lab notes and reconstructed with AI
assistance. Verify technical details against original lab output before
publishing.*

