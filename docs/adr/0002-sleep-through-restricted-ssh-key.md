# Servers are put to sleep through a restricted SSH key

The gateway puts a server to sleep by connecting over SSH with a key that may run only one script on that server, instead of installing an agent there. The script refuses while someone is logged in over SSH and otherwise suspends or powers off the server, so servers need no extra program running and the gateway cannot do anything else on them.
