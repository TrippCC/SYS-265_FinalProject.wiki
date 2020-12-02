**These two servers will act as a file server for our network. All of the data stored on these two machines should be accessible as if it was on the local machine. DFS is a really convenient way to share files and information among users and computers in a domain.**

#### First Time Setup
1. Set a static IP Address for both of the machines, change the PC Name using `sconfig`.
     1. DFS01
           1. IP Address - 172.16.1.115
           1. Hostname - DFS01
     1. DFS02
           1. IP Address - 172.16.1.110
           1. Hostname - DFS02
1. Again using `sconfig`, join the final.local domain by following the menu options and entering a Domain Administrator's username and password. 
1. If these steps were followed, both DFS01 and DFS02 should be joined to the domain.