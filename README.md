# Video Sampling and Frame Extraction

This project uses Python and OpenCV in Google Colab to sample a long video and extract four labeled frames, one from the midpoint of each equal quarter.

## Contents

- `notebooks/Video_Frames_Project.ipynb` — notebook with the video download, metadata inspection, quarter calculations, frame extraction, annotation, and display steps.
- `docs/Project_Brief.pdf` — assignment requirements.
- `requirements.txt` — Python packages used by the notebook.

## Run

Open the notebook in Google Colab and run its cells. It downloads the video from the URL in the notebook, checks that it is longer than one hour, calculates the midpoint frame for each quarter (12.5%, 37.5%, 62.5%, and 87.5%), writes each frame number on its image, and creates a ZIP of the four images.

The supplied notebook has no saved cell outputs, and the provided files do not include the four generated frame images. Run the notebook to create them.


