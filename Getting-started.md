## Linux

After successfully installing the requirements, we give Octosuite execution permision with chmod:
```
sudo chmod +x octosuite
```

![Screenshot_20220414-004443](https://user-images.githubusercontent.com/74001397/163282620-a5307969-bcce-49d1-ad3c-c3ea0f78fb44.jpg)


And then we execute it:
```
sudo ./octosuite
```
![Screenshot_20220414-004507](https://user-images.githubusercontent.com/74001397/163282716-41ace7fc-ee04-4c95-985e-68dd3286682c.jpg)

> **Note**:
On termux (non-rooted) run the above commands without sudo.
***

>> Octosuite should be able to start with the following commands on non-linux machines:

## Windows 
```
python3 octosuite
```

## Mac
```
python3 octosuite
```

> **Note**:
 Upon launch, Octosuite will attempt to create a .logs folder (if it does not already exist) where session logs will be stored.
>> Termux users (non-rooted) will have to manually create the folder with the command:
```
mkdir .logs
```