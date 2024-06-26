Welcome to the Neural-Networks-Enhanced-Lossless-Text-Compression wiki!

**Requirements:**
1. NVIDIA GeForce RTX 4080
2. Python 3.10.12
3. Pytorch  2.2.2
4. Tensorflow  2.11.0 (FOR XLA)

**Procedure:**
   1. Install the requirements ensuring that there are no dependency conflicts
   2. Compress any text file you have by using the compress.py code
   3. Change the path variable to the required file's path
   4. For PDFs utilise the read_PDF function to first extract the text from PDF to a text file and then proceed to compress the text file as 
      illustrated in the code 
   5. For using the adaptive huffman method, you can copy paste the function or import the function as a user defined library

**Information about Hyperparameters:**

1. _input_length:_ Refers to the number of ASCII characters from the input text that we would like to compress
2. _context_size:_ Refers to the number of characters that is used as a context for the transformer block to predict the next next token

**Domain Specific Compression:**

**_Fine-tuning_: **To fine tune the model you can use the fine_tuning.py code and insert a input file as 'input.txt' . You can test the compression performance from any checkpoint by using the compress.py code. Modify the code as follows.

_extensive_test('<file_to_be_compressed_path>.txt', '<current_directory_path>/fine_tuning_weights/checkpoint-XXXX')_

**_Knowldge Distillation:_ **To knowledge distil  gpt2 you can use the fine_tuning.py code and insert a input file as 'input.txt' . You can test the compression performance from any checkpoint by using the compress.py code. Modify the code as follows.

_extensive_test('<file_to_be_compressed_path>.txt', '<current_directory_path>/Knowledgdistillation_weights/checkpoint-XXXX')_

