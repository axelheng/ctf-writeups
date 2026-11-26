# CTF Writeups

Collection of Fun and Interesting Challenges! 

## Challenges

### CourseRekt

CourseRekt uses colliding username IDs and has a race condition in its workload validation. Six concurrent users can share one account directory and bypass the 23-MC limit.

- [Challenge files and writeup](NUS-Greyhats-CTF/dist-courserekt/courserekt-writeup.md)

### n00bcak's Last Straw

This challenge uses a buffer overflow to corrupt a linked-list pointer and trigger the registered `SIGSEGV` handler. Awarded Top 3 prize for Best Writeup.

- [Challenge files and writeup](NUS-Greyhats-CTF/n00bcaks-last-straw)

### GreyLogin

GreyLogin stores the complete login form in the session, allowing an attacker to add `role=admin` and access the administrator dashboard.

- [Live challenge](http://challs.nusgreyhats.org:36171)
- [Challenge files and writeup](NUS-Greyhats-CTF/dist-greylogin/greylogin-writeup.md)
