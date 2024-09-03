Welcome to the Braddel_mat_mengem_Avatar wiki!

To test the schreifmaschinn.lu API in a NEXTJS/React application, I first created a new local project from scratch on my computer with the command `npx create-next-app@latest`. 

![]()

I asked ChatGPT to convert the curl command to post a .wav file to the schreifmaschinn.lu API to a NextJS app.    

``` 
curl -X 'POST' \
  'https://leonie.schreifmaschinn.lu/api/v1/listen' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'audio_file=@00002.wav;type=audio/x-wav'
```
Here is the response from ChatGPT :    

![]()

I replaced the code in the file `app/page.tsx` with the script provided by ChatGPT, with the prefix `"use client";`, to comply to the [Rules of Hooks](https://react.dev/warnings/invalid-hook-call-warning).

In the next step I executed the commands `rpm install` and `npm run dev` in the project folder. Here are the related logs written to the terminal:   

[]()

To test the application I entered the url localhost:3000 in a Chrome browser and uploaded an audio .wav file with the spoken first sentence of the epos "De Nordwand and d'Sonn". It works like a charm. Here are the results:   

[]()
