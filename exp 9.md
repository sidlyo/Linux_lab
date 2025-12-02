---
title: exp 9
updated: 2025-12-02 13:10:59Z
created: 2025-12-02 13:09:19Z
latitude: 30.31649450
longitude: 78.03219180
altitude: 0.0000
---

## Experiment [9]: [Shell Programming continued, System Performance Monitoring]
### Name: Omkareshwar Chaubey, Roll No: 590025556 Date: 2025-11-20

### AIM:
* [To learn Basics of Shell programming]

### Requirement:
* [Any linux distro, any kind of text editor (vs code, vim, notepad, nano,etc)]

### Theory:
* [learning the command line ,looping ,funtion and conditional statements.]

## procedure & observations

## Exercise 1:
* [largest file]

## task statement: 
* [write the script in shell programming]

## Explanation: 
* [Write a script to find the largest file in a given directory.]

## command(s):
```
#!/bin/bash


read -p "Enter directory path: " dir


if [ ! -d "$dir" ]; then
    echo "Error: Directory '$dir' does not exist."
    exit 1
fi


largest_file=$(find "$dir" -type f -exec du -h {} + | sort -hr | head -n 1)

if [ -z "$largest_file" ]; then
    echo "No files found in directory '$dir'."
else
    echo " Largest file in '$dir': $largest_file"
fi
```

## output:

![8508694eb97d8e8b382e7828124fc870.png](../_resources/8508694eb97d8e8b382e7828124fc870.png)


# Exercise 2: [count]

## Task statement:
* [count number of .sh files]

## Explanation:
* [Create a script that counts how many .sh files exist in /home/user.]

## command(s):
```
#!/bin/bash

dir="/home/astik"


if [ ! -d "$dir" ]; then
    echo "Error: Directory '$dir' does not exist."
    exit 1
fi


count=$(find "$dir" -maxdepth 1 -type f -name "*.sh" | wc -l)

echo "Number of .sh files in '$dir': $count"
```

## output:
![2fa622a7cea153b323ac3a7dbc495b17.png](../_resources/2fa622a7cea153b323ac3a7dbc495b17.png)

## Exercise 3: [CPU]

## Task Statement:
* [writing a script]

## Explanation:
* [Write a script to monitor CPU usage every 10 seconds and log to a file.]


## command(s):
```
#!/bin/bash

LOGFILE="cpu_usage.log"


echo "Timestamp,CPU_Usage(%)" > "$LOGFILE"


while true; do
    
    cpu=$(top -bn1 | grep "Cpu(s)" | \
          awk '{usage=100-$8; printf "%.2f", usage}')  # idle = $8, usage = 100-idle
    
    
    timestamp=$(date +"%Y-%m-%d %H:%M:%S")
    
    
    echo "$timestamp, $cpu"
    
   
    echo "$timestamp,$cpu" >> "$LOGFILE"
    
   
    sleep 10
done
```
## output:
![83c6e6c9691f730de80d840e8598d0de.png](../_resources/83c6e6c9691f730de80d840e8598d0de.png)

## Exercise 4: [newuser]

## Task Statement:
* [create a script]

## Explanation:
* [Create a script that adds a new user and sets default permissions for their home directory.]

## command(s):
```
#!/bin/bash

read -p "Enter new username: " username


if id "$username" &>/dev/null; then
    echo "Error: User '$username' already exists."
    exit 1
fi


sudo useradd -m "$username"


sudo chmod 700 "/home/$username"


sudo passwd "$username"

echo " User '$username' created with home directory /home/$username"
echo "   Permissions set to 700 (owner only)"
```
## output:
![713fa79dfcf4e4498319ed9ed4f913c1.png](../_resources/713fa79dfcf4e4498319ed9ed4f913c1.png)

 ## Result
 * The exercise were successfully completed for basic and looping,conditional statements and funtion in shell scripting.