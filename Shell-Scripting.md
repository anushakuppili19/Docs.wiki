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

<img width="540" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/41caf6ef-a5dc-4fe7-9da4-3e155ad639f6">

***

<img width="278" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/3d62aa69-0e67-4132-8002-985396999f69">


<img width="442" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/4a48687d-68fc-4033-a25b-eca196fe47cd">

<img width="550" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/0629d640-7cd9-41a6-ad64-cf75637c1fd7">


<img width="532" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/9bfd6689-794e-4520-b158-74032a211aed">

<img width="379" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/07477c3f-3c69-41a2-a857-fe74c1cdc522">

***
<img width="374" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/5696da7c-603e-4bfb-ba64-1367252d35fc">

<img width="400" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/99c1addb-7bc9-4d9e-891c-b37508cda4ca">

***

<img width="323" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/145e5f93-da38-4058-8abf-1484de742be8">


***

<img width="361" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/76df0ab2-e908-45f3-b186-f9a34e0b8047">


***
<img width="547" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/8a8180b0-927d-4d2c-8235-1c21a22768e9">

***

<img width="375" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/bdbffa18-46f0-4763-a620-138499d70d8d">

***
<img width="370" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/53e3cd15-b11f-4242-96d2-580d8622603c">

***
<img width="560" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/3c39bc5b-d27d-4451-a12e-4b3887a1916a">

***
<img width="501" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/3ad3f866-33e9-47ef-b063-239fc9829e33">

***

<img width="299" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/94d9a15f-2e24-4abd-bd37-c76a75c4826f">

***
<img width="569" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/ba0ec679-eda3-40d9-bbaa-efe8bbcd8582">

***
<img width="379" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/0e34406c-1ab9-45b0-9c78-21a522c845f6">

***
`# Create a function
function get_number_wins () {

  # Filter aggregate results by argument
  win_stats=$(cat soccer_scores.csv | cut -d "," -f2 | egrep -v 'Winner'| sort | uniq -c | egrep "$1")

}

# Call the function with specified argument
get_number_wins "Etar"

# Print out the global variable
echo "The aggregated stats are: $win_stats"`
<img width="248" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/a85a77de-ca47-44ab-972e-68f077e0a167">

***

<img width="320" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/11ef2191-cd53-49c6-85ee-354ecef75d5b">


***
<img width="557" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/92202a7d-e571-4349-98e8-a99fefa772c8">

***
<img width="554" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/befecc0d-c339-4af0-9d16-8e4caaaffb12">

***
<img width="565" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/d8c08075-6fce-40f9-8014-d254b41b3059">

***
<img width="575" alt="image" src="https://github.com/anushakuppili19/Docs/assets/137825653/29e7fea6-6239-4478-9a7c-79cafdbc3cfa">

***
