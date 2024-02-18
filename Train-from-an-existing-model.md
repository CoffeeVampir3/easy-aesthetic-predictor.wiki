Download the pretrained model weights here if you haven't already <https://huggingface.co/Blackroot/Anime-Aesthetic-Predictor-Medium/tree/main>

## Dataset prep:

Run the first line of code in "trainer.ipynb" it will make a folder named "data" and 11 directories literally named 0-10. It will look like this: 
![image](https://github.com/CoffeeVampir3/easy-aesthetic-predictor/assets/48565901/9dd22114-4d7e-4047-9469-69786222ef16)

Simply place your .jpg or .png images into the appropriate score bucket, by hand or using whatever data processing tools you would like.

Run the trainer. The training process is set up to run for 30 epochs, which is certainly too long. You can and should manually stop the notebook when the testing set loss (not the training set loss) stops improving much. (The RMSE staying the same is also a good indicator to stop training.) Feel free to play with the learning rate.

## Running oom?

This trainer was setup with a 24GB card in mind. Adjust the batch size at the top of the trainer to reduce the amount of vram the trainer will take. 