Hey everyone!  I'm Paul, I'm a 3rd year PhD student in CSE, studying under Prof. Chattopadhyay and Prof. X.  I'm currently studying how to build ViT (Vision Transformer) models to understand hyperspectral remote sensing data, and also trying to figure out neat ways to apply those ViT's.

# Ask me about:
* ViT Models
* Machine Learning in general (I TA for CSE40)
* The EMIT Dataset
* Remote sensing/satellite imagery data

# Projects:
1. Building and training a ViT Encoder network to convert hyperspectral data cubes into transformer tokens
    * To do this, I used masked autoencoding, where we slice the data cube into 16x16x15 tokens, drop out 75% of them, then challenge the network to relearn the dropped tokens in order to reconstruct the entire hypercube from only 25% of its information.  This forces the network to learn the informational relationships within a hypercube.
    * High Score: PSNR: 42.56, SSIM: 0.9811
    <img width="781" height="398" alt="image" src="https://github.com/user-attachments/assets/ca04f236-4ddb-403f-9db1-1ea2231994e4" />
    <img width="762" height="400" alt="image" src="https://github.com/user-attachments/assets/abc1be6e-64cb-4fdf-b62b-cc4bc18543ad" />
    <img width="778" height="405" alt="image" src="https://github.com/user-attachments/assets/f63c3836-a34d-49a4-8adc-c8ca4e5a63c4" />

2. Freezing the encoder weights of the ViT Encoder then attaching it to a binary classifier for "plume vs no plume" on a chipwise basis.  WIP...


# Neat Papers I've Found:
