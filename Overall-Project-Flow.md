diagram?

* Step 1 - Have humans annotate the shoes (or make some sort of accept/reject decision if shown annotations). 
* Step 2 - Collect the data and preprocess the annotations.
   * This should include creating a file with columns for 
     * filename, 
     * annotated shape, and 
     * the coordinates of the rectangular box. 
   * We should also use the human annotation to store the cropped images in a folder. 
   * Any preprocessing should also be applied to the images in this step (for example contrast enhancement). 

* Step 3 - This is the model building phase (assuming we are going with a RCNN as of now). 
   * We take the images from Step 2 and leverage transfer learning (with or without additional fine tuning of the convolutional blocks) to build a classification model. 
     * Currently all the images from Step 2 were being reshape to 224 x 224 before being fed into the CNN model. 
     * One potential area worth exploring would be to leverage the GlobalMaxPooling2D layer just after the last convolutional layer of the pretrained networks. This would make the model agnostic of the image dimensions during prediction time. Because of how batching works in Keras we would have to find images of same shape (within a threshold) to be batched together for computational considerations. 

* Step 4 - Generate Region Proposals (currently only know of Selective Search). There are fast, and quality modes for selective search. 
   * The quality mode takes a long time but results in better region proposals. 
   * If the model is not shape agnostic, reshape the generated region proposals to the requisite shape and get its class probability distribution. 
   * If the model is shape agnostic pass the region proposal as it is without reshaping and get its class probability distribution. 
   * Decide on a cutoff value (default is 0.5) beyond which we deem the image as a positive instance of the corresponding class. 

* Step 5 - Apply Non Maxima Suppression, this would need a cutoff for the overlap Intersection over union area. Beyond this overlap we would get rid of all the boxes but the one with the highest predicted probability. 

* Step 6 - Integrate all the steps in a final end-to-end app which takes in an uploaded image and shows the predicted class regions. 