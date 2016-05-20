# How to use `file` module

## Create a file on file system (SPIFFS)

```lua
file.open("yourFile.lua","w+")  -- if the file is not exist, create one
file.write("Input your content here")
--file.writeline("Your content here")  -- write a line
file.close()
```

## Read an existing file from file system

```lua
file.open("yourFile.lua","r")
file.read()  -- Use file.read(n) to read the first n characters of the file
--file.readline()  -- read a line
file.close()
```

## Append something new to an existing file

```lua
file.open("yourFile","a")
file.write("Your content here")
file.close()
```