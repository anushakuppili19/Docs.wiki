Welcome to the Shell-Scripting wiki!

![image](https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/7751950c-d792-4ebc-a8cc-7a0f7bb07bd2)

***

![image](https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/c673282f-a357-4993-881c-fa6e78e78746)

***


Shell pipelines to Bash scripts

In this exercise, you are working as a sports analyst for a Bulgarian soccer league. You have received some data on the results of the grand final from 1932 in a csv file. The file is comma-delimited in the format Year,Winner,Winner Goals which lists the year of the match, the team that won and how many goals the winning team scored, such as 1932,Arda,4.

Your job is to create a Bash script from a shell piped command which will aggregate to see how many times each team has won.

Don't worry about the tail -n +2 part, this just ensures we don't aggregate the CSV headers!

Instructions

Create a single-line pipe to cat the file, cut out the relevant field and aggregate (sort & uniq -c will help!) based on winning team.

<img width="186" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/f9cbcd4f-eb1d-49b0-9363-1ef8b4eca362">
<img width="449" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/fb88d270-5e03-4a24-abba-6b71abfce90b">


***


<img width="523" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/5761d260-cd23-44a7-95ab-aab02281ae5c">


***
<img width="515" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/e2331c2f-f6ba-4430-8766-31a0ef436acc">


***

<img width="563" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/2d026c6d-62d2-4fb2-b9fa-b9a7dad0aeff">

***

