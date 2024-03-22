If you don't want to use command line, [Stacher](https://stacher.io/) is an excellent GUI for youtube-dlp. 


## Setting up Stacher for NND:

### Download Stacher from [https://stacher.io/](https://stacher.io/)

### Open Stacher after you're finished installing, should look something like this:
![Untitled-1](https://github.com/mn7216/Vocalost/assets/94876457/35355332-fbc4-4d28-9a6c-07fa14e7efe7)

### Click here
![image](https://github.com/mn7216/Vocalost/assets/94876457/c7478811-a643-4bf5-b2e7-844b521154f1)

### It should open and look like this:



![image](https://github.com/mn7216/Vocalost/assets/94876457/20647289-0111-4aec-8fe6-148fae694bca)

### I recommend making a separate directory just for these videos, they can add up quickly, especially if you download playlists.

### For the output format, I recommend 
```
%(title)s%(id)s.%(ext)s
```
### (copy/paste). Basically this means the file will be called "(videotitle)(NND ID)(file extension)". For example: "Hatsune Miku - Stacher Tutorial sm1234567.mp4

### Do not turn "Restrict file names" on, and turn it off if it's on. This will break Japanese titles.

### Ignore the "Disable *.part file" option and scroll down to "Extras"

![image](https://github.com/mn7216/Vocalost/assets/94876457/a854f39e-738a-4801-a68d-60e2314f3b4f)

### I would recommend turning these three options on for archival purposes. There is also an option below them to download the thumbnail.

### After you're done there, click on "Advanced"

![image](https://github.com/mn7216/Vocalost/assets/94876457/5ffd1915-09fb-4ede-a9c7-ee51a5f5f9b0)

### It'll pop up with a warning saying "Only enter if you know what you're doing" or something, click yes.

### Ignore everything, scroll down until you get to "Always run with these arguments"
![image](https://github.com/mn7216/Vocalost/assets/94876457/6417f77a-8f0c-45e1-91ae-c86b5236527d)

### Click the little lock next to it. This will allow you to edit it.
![image](https://github.com/mn7216/Vocalost/assets/94876457/909a7525-32cf-488f-9254-cdba8e468285)

### Copy & Paste this into the box:
```
--downloader,, aria2c,,
```

### This allows us to download videos from NND much, MUCH faster. This will usually get your download speed from minutes to seconds per video.

### Click "Cool, I'm done here"
![image](https://github.com/mn7216/Vocalost/assets/94876457/912f4383-8970-49cf-9270-2a28f7b84025)

### Once you're back on this screen, you're good to go! Just paste a video URL in the bar, and it should be downloaded to the folder you specified.

![image](https://github.com/mn7216/Vocalost/assets/94876457/0da56e80-b26f-4d71-878f-4db82ad48250)

### Closing note: Sometimes, websites have different formats. You may have to change formats depending on the website. For example, using "BESTVIDEO+BESTAUDIO" might not work on NND.

### In this case, click here:
![image](https://github.com/mn7216/Vocalost/assets/94876457/9dd5bb39-93ee-4b8e-a4da-4d3ab8ce6cba)

### It should open a small menu that looks like this:
![image](https://github.com/mn7216/Vocalost/assets/94876457/dcd32f30-3c9f-4c4d-9aa4-4732dddeabfa)

### I recommend the two options I underlined. If one does not work, try the other. I haven't found anywhere that one of these two fails yet. These will download the video in the best quality and audio available.



