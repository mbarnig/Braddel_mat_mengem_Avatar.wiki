Welcome to the Braddel_mat_mengem_Avatar wiki!

To test the schreifmaschinn.lu API in a NEXTJS/React application, I first created a new local project on my computer, from scratch, with the command `npx create-next-app@latest`. 

![my-app](https://github.com/mbarnig/Braddel_mat_mengem_Avatar/blob/master/public/my-app.png)

![project](https://github.com/mbarnig/Braddel_mat_mengem_Avatar/blob/master/public/project.png)

I asked ChatGPT to convert the following curl command, about posting a .wav file to the schreifmaschinn.lu API, to a NextJS app :        

``` 
curl -X 'POST' \
  'https://leonie.schreifmaschinn.lu/api/v1/listen' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'audio_file=@00002.wav;type=audio/x-wav'
```
Here is the response from ChatGPT :    

![ChatGPT anwser](https://github.com/mbarnig/Braddel_mat_mengem_Avatar/blob/master/public/chatgpt-nextjs.png)

I replaced the code in the file `/app/page.tsx` with the script provided by ChatGPT, with the prefix `"use client";`, to comply to the [Rules of Hooks](https://react.dev/warnings/invalid-hook-call-warning).

In the next step I executed the commands `npm install` and `npm run dev` in the project folder. Here are the related logs written to the terminal:   

![Compilation](https://github.com/mbarnig/Braddel_mat_mengem_Avatar/blob/master/public/success.png)

To test the application, I entered the url localhost:3000 in a Chrome browser and uploaded an audio .wav file with the spoken first sentence of the epos "De Nordwand an d'Sonn". It works like a charm. Here are the results:   

![Browser 3000](https://github.com/mbarnig/Braddel_mat_mengem_Avatar/blob/master/public/browser-3000.png)
