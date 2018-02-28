# Setting a badge to your hostname
`printf "\e]1337;SetBadgeFormat=%s\a" $(hostname | b64encode -r /dev/null`