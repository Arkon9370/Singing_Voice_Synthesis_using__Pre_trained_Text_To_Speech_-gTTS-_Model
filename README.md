Singing Voice Synthesis using Pre-trained Text-To-Speech (gTTS) Model
=====================================================================

This project demonstrates a creative approach to singing voice synthesis by combining a procedurally generated musical track with a spoken voice track generated from lyrics using Google's Text-to-Speech (gTTS) model. The system generates a simple but pleasant harmony, converts text-based lyrics into speech, and then mixes these two audio sources to create a final "song." This notebook is a great example of how different audio manipulation libraries like gTTS and pydub can be orchestrated to produce a creative audio output.

Overview
--------

The core idea is to synthesize a singing voice without a complex singing model. Instead, it cleverly layers a spoken version of the lyrics over a melodic and harmonic background track. The result is an audible song where the lyrics are clearly articulated, and the music provides a tonal context. This project is designed to be simple, easy to run, and highly customizable.

Workflow
--------

The project is broken down into a series of clear steps to generate the final audio file:

1.  **Dependency Installation**: The first step is to install the necessary Python libraries for the project, which are pydub for audio manipulation and gTTS for text-to-speech conversion.
    
2.  **Background Music Generation**: A background music track is generated programmatically using NumPy.
    
    *   A function generate\_background\_music creates a melody from a list of frequencies (in this case, a C Major scale).
        
    *   To make the music more interesting, a harmony note (a major third below the melody) is generated and combined with each melody note.
        
    *   The melody is repeated to ensure the music is long enough to accompany the full lyrics.
        
3.  **Voice Generation from Lyrics**:
    
    *   The user provides lyrics as a string of text.
        
    *   The gTTS (Google Text-to-Speech) library is used to convert these lyrics into a spoken audio track. The language and top-level domain (e.g., 'co.in' for an Indian accent) can be customized.
        
    *   The generated speech is saved to an in-memory byte stream.
        
4.  **Audio Mixing**:
    
    *   The generated music (as a NumPy array) and the spoken voice (from the byte stream) are both loaded into pydub's AudioSegment objects.
        
    *   The background music's volume is reduced to ensure the lyrics are clearly audible.
        
    *   The voice track is then overlaid on top of the quieter music track.
        
5.  **Final Output**:
    
    *   The final mixed audio is exported as an MP3 file (final\_song.mp3).
        
    *   An audio player is displayed directly in the notebook's output, allowing the user to listen to the generated song immediately.
        

Prerequisites
-------------

*   A Python environment (like Google Colab or a local Jupyter Notebook setup).
    
*   An active internet connection for the gTTS library to access Google's Text-to-Speech API.
    

Dependencies
------------

You will need the following Python libraries. The first cell in the notebook handles their installation:

*   pydub
    
*   gTTS
    
*   numpy
    
*   IPython (for displaying the audio player)
    

How to Use
----------

1.  Open the code.ipynb notebook.
    
2.  Run the first cell to install pydub and gTTS.
    
3.  Run the second cell. This will execute the entire process: music generation, voice synthesis, mixing, and saving the output.
    
4.  The final song will be saved as final\_song.mp3 in your environment, and an audio player will appear in the output of the cell for you to listen to the result.