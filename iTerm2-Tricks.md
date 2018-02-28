# Setting a badge to your hostname
A coworker wanted to know how I displayed the hostname in the upper right-hand corner of my terminal windows to our production machines.  Here's the code that does it:

```
printf "\e]1337;SetBadgeFormat=%s\a" $(hostname | b64encode -r /dev/null)
```

But I wind up doing a lot of things besides that.  First, in my `.bashrc`, I source a `.bash_employer` that has special configuration for my current employer.  In that file, I define an array of hostnames that are "production":

```
PRODUCTION_SERVERS=( host1 host2 host3 )
```

And then I define a Bash function that I can use to determine if the current machine is a production machine:
```
function is_production_server () {
  if [[ "$PRODUCTION_SERVERS" != "" ]]; then
    IFS=':' read -r -a array <<< "$PRODUCTION_SERVERS"
    for index in "${!array[@]}"; do
      if [[ "${array[index]}" == "$HOSTNAME" ]]; then
        true
        return
      fi
    done
  fi
  false
}
```

And a function to allow me to set the background color of the window:
```
function bgcolor () {
  printf "\e]1337;SetColors=%s=%s\a" "bg" "$1"
}
```

And then, finally, I can have an if block that sets the terminal window to remind me that it's a production machine:
```
if is_production_server; then
  bgcolor    880000 # a dark red
  printf "\e]1337;SetBadgeFormat=%s\a" $(hostname | b64encode -r foo)
fi
```