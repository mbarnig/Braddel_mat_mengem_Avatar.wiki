Here comes the modified script of the function 'function transcribeAudio':       

```  
  async function transcribeAudio(audioBlob: Blob) {
    try {
      // Convert Blob to File
      const audioFile = new File([audioBlob], "recording.wav", {
        type: "audio/wav",
      });
      
        const formData = new FormData();
        formData.append('audio_file', audioFile);      
        const res = await fetch('https://leonie.schreifmaschinn.lu/api/v1/listen', {
        method: 'POST',
        headers: {
          'accept': 'application/json',
        },
        body: formData,
        });

      const response = await res.json();
      setResponse(response); 
      const transcription = response.text;
      console.log("Transcription: ", transcription);
      setInput(transcription);
      setDebug(transcription);
      setIsLoadingChat(true)
      handleSubmit();
    } catch (error) {
      console.error("Error transcribing audio:", error);
    }
  }
```
 
