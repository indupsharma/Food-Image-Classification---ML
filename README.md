# Food-Image-Classification-using-Machine-Learning-models
This Project studies in depth about the various foods and categorize them using machine learning models. There will be another repository that will have advanced version using GPT models to study further. This projects aim is to make coding understandable for anyone learning to code.

This project code has been developed with comments that include links for whatever information I could find, in order for anyone to learn more in depth as to why and which libraries are used for coding here(as for my documentation for future reference). Using those links one can gain more insights on libraries with examples also find other topics.


This project uses the Food For Machine Learning dataset by Fülöp Bettina-Elena and Cristea Ioan (MIT License), available at https://github.com/cristeaioan/ffml_dataset. The dataset is not included in this repository. To reproduce the results, clone it into data/ffml_dataset.

Pixels are stored as 0 to 255. We divide by 255 to rescale them to 0 to 1, a standard step that many models (especially neural networks) expect. Our scikit-learn pipelines also standardize the features, so it doesn't change these particular results, but it's a good habit to keep.
