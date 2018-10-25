# BioPatRec

BioPatRec is a platform for advanced prosthesis development created and maintained by Ortiz-Catalan. This project adds LSTM networks to the software classification module.

Reference article for this platform: [Ortiz-Catalan, M., Brånemark, R., and Håkansson, B., “BioPatRec: A modular research platform for the control of artiﬁcial limbs based on pattern recognition algorithms”, Source Code for Biology and Medicine, 2013, 8:11](https://scfbm.biomedcentral.com/articles/10.1186/1751-0473-8-11).

[For a thorough understanding of the platform check the vendor's website](https://github.com/biopatrec/biopatrec/wiki).

# LSTM

LSTM networks are a type of artificial neural network capable of working with a very wide range of problems, such networks are used in this project to recognize different patterns of movements according to the myoelectric signal.

# License

The software has the same original BioPatRec license, feel free to distribute and modify.

# Operation

The LSTM network has been added to the graphical interface of BioPatRec and allows the user to choose the number of neurons in the hidden layer. Other changes can be made directly in the code, several configurations of the networks can be tested (maximum number of iterations, hyperparametros, numbers of layers ... atc). To access such functionalities, the user must go to the /biopatrec-4.0/PatRec/LSTM folder, which contains the LSTM_Init.m function, which can be changed according to the network model to be created. Modulo was developed and tested on Linux.

