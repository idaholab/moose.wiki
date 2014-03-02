## Run a piece of code on every line of the MOOSE directory

`
find . \( -name '*.[Chi]' -or -name '*.py' -or \( -name "contrib" -or -name "libmesh" \) -prune -and -type f \) -print0 | xargs -0 perl -pli -e "<YOUR SUBSTITUTION REGEX HERE (i.e. s///)>"
`