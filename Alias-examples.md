##### weather:

/alias add weather /exec -noflush curl -s http://wttr\.in/$1

##### Calculator (output to local buffer):

/alias add calc /exec -norc awk -vstring="$* = " "BEGIN{ print string, $* }"

##### Calculator 2 (output to channel):

/alias add calc /exec -sh -o echo '$*' | bc

##### shorten url (output to channel):

/alias add shoren /exec -o -norc curl -s http://tinyurl.com/api-create.php?url=$1