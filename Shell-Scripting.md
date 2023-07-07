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

<img width="570" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/381c73ae-9107-42db-bec8-4162934c924d">

***
<img width="260" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/23305e92-e76e-47fc-8316-91167008cc90">

<img width="371" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/47feed3e-4700-4276-be75-b493796d1a62">

***

<img width="565" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/85cd495c-e380-4a90-b4ff-e945218b08bf">

***
<img width="413" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/cfe161bb-b4d6-43e8-aeb0-7469d0c35620">

***
<img width="566" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/f38c1c49-f25f-4291-901b-30917e9be373">

***
<img width="560" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/349cfd3e-109e-4566-a0dd-5b7b83595967">

***
<img width="419" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/161ca371-25ae-42eb-8bc0-cc0a812372fb">

***
<img width="309" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/727eaac2-46e1-4cad-beaa-74a81fd3e60a">

***
<img width="478" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/2410813f-2015-4076-8740-425796b7e4ce">

***
<img width="346" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/4dc61ddd-426b-4a07-8e9b-10851725891c">

`# Create empty associative array
declare -a "model_metrics"

# Add the key-value pairs
model_metrics[0]=(model_accuracy,98)
model_metrics[1]=(model_name,"knn")
model_metrics[1]+=(model_f1,0.82)`

<img width="538" alt="image" src="https://github.com/anushakuppili19/Shell-Scripting/assets/137825653/69f630e9-010b-4f4c-b7c0-77f81eb3602e">

***
<img width="527" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/440d1460-a140-44be-91f6-ef118300ff3b">


<img width="339" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/04ec629e-485d-4128-94b6-a144db5c1eb2">

<img width="414" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/6e9f8c79-f47c-42e7-9109-991d3f4f31f8">

<img width="548" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/f4026682-f73d-46db-91fc-1e9b96a2df4e">
