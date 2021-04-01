## Background

In order to solve user issues, the SODA Team usually needs to take a look at user log files. Currently, there are two types of log files detailed below that SODA will ask from users when we receive an issue report.

Types of log files: 
1. Server-side log files (Python)
2. Client-side log files (Renderer)

## How to obtain the log files 

**1. Server-side log files (Python)**

* Windows: `C:\Users\your_username\SODA\python-log`
* MAC: `/home/_your_username_/SODA/python-log`
* Ubuntu: `/home/_your_username_/SODA/python-log`

**2. Client-side log files (Renderer)**

* Windows: `C:\Users\_your_username_\AppData\Roaming\SODA\logs`
* MAC: `/home/_your_username_/.config/SODA/logs`
* Ubuntu: `/home/_your_username_/.config/SODA/logs`

## Common issues regarding the log files

**1. Unable to find the `AppData` or `.config` folder**

**Solution**:

* For Windows users: It is very likely that the `AppData` folder is hidden on your computer. To learn about how to show hidden folders, please visit [here](https://support.microsoft.com/en-us/windows/view-hidden-files-and-folders-in-windows-10-97fbc472-c603-9d90-91d0-1166d1d9f4b5#:~:text=Open%20File%20Explorer%20from%20the,folders%2C%20and%20drives%20and%20OK.).

* For Ubuntu users: It is very likely that the `.config` folder is hidden on your computer. To learn about how to show hidden folders, please visit [here](https://help.ubuntu.com/stable/ubuntu-help/files-hidden.html.en#:~:text=If%20you%20want%20to%20see,files%20that%20are%20not%20hidden.).

* For Mac users: It is very likely that the `.config` folder is hidden on your computer. To learn about how to show hidden folders, please visit [here](https://www.ionos.com/digitalguide/server/configuration/showing-hidden-files-on-a-mac/#:~:text=Keyboard%20shortcuts%20are%20probably%20the,keys%20at%20the%20same%20time.).