
# LAB - 1

## Read a Text as Secret and covert to Binary then Embedded, Extract the Embedded Text from the Image

### Encoding the Message

```

%Encoding the message
cover=imread('80.bmp'); % reads the image
[row,column]=size(cover); % calculates the size of the cover and
% stores the number of rows in row and the number of columns in column
L=256; % number of gray levels
stego=cover; % creates a copy of the original cover image named stego
 
message=input('Enter the message to be hidden: ','s');
len=strlength(message)*8; % calculates the length of the message in bits
ascii=uint8(message); % converts the message into ASCII values.
binary_separate=dec2bin(ascii,8); % converts each ASCII value into an 8-bit binary representation
binary_all=''; %binary_all will have the entire sequence of bits of the message
for i=1:strlength(message)
binary_all=append(binary_all,binary_separate(i,:));
end
 
count=1; %initializing count with 1
 % Nested loops iterate over each pixel of the cover image
for i=1:row
for j=1:column
%for every character in the message
if count<=len
%Obtain the LSB of the grey level of the pixel
LSB=mod(cover(i,j),2);
%Convert the bit from the message to numeric form
a=str2double(binary_all(count));
 
%Perform XOR operation between the bit and the LSB
temp=double(xor(LSB,a));
%Change the bit of the stego image accordingly
stego(i,j)=cover(i,j)+temp;
count=count+1;
end
end
end
 
subplot(1,2,1);
imshow(cover);
title('Cover Image');
 
subplot(1,2,2);
imshow(stego);
title('Stego Image');
 
```

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/851400da-072b-4dc2-9b57-ecd4657ba71f)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/cdc2c11d-2085-468b-8d60-7bde98abe83b)

### Extracting the Embedded text

```
%Decoding the message
count=1;
message_in_bits='';
for i=1:row
for j=1:column
%For all the characters in the message
if count<=len
 
%Retrieve the LSB of the intensity level of the pixel
LSB=mod(stego(i,j),2);
 
%Append into message_in_bits to get bit sequence of message
message_in_bits=append(message_in_bits,num2str(LSB));
 
count=count+1;
end
end
end
 
%Converting the bit sequence into the original message
i=1;
original_message='';
while i<=len
%Take a set of 8 bits at a time
%Convert the set of bits to a decimal number
%Convert the decimal number which is the ascii value to its corresponding character
%Append the obtained character into the resultant string
original_message=append(original_message,char(bin2dec(message_in_bits(1,i:i+7))));
i=i+8;
end
 
disp(['The original message is: ',original_message]);
```

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/d365a8a3-f200-4da7-ae80-13e55318b4c0)


***

# LAB - 2

## Calculate the `psnr` for the Stego Image and Perform Visual Attack and Histogram Attack

```
% Calculate PSNR for the stego image
%psnr_value = psnr(stego, cover);
%disp(['PSNR for the stego image: ', num2str(psnr_value), ' dB']);
 
 % Convert images to double precision for calculations
originalImage = im2double(cover);
stegoImage = im2double(stego);

% Compute Mean Squared Error (MSE)
mse = sum(sum((originalImage - stegoImage) .^ 2)) / (numel(originalImage));

% Maximum pixel value (assuming 8-bit images)
maxPixelValue = 255;

% Calculate PSNR
psnr = 10 * log10((maxPixelValue ^ 2) / mse);

fprintf('Peak Signal-to-Noise Ratio (PSNR): %.2f dB\n', psnr);
```

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/44e9db93-689a-48ed-8251-9dc3d7fd0caa)


***

# LAB - 3

## Calculate the `psnr` for the Stego Image and Visual Attack and Histogram Attack for Sequential and Random LSB

```
% Visual Attack: Display the cover image and the stego image side by side for visual inspection
figure;
subplot(1,2,1);
imshow(cover);
title('Cover Image');
subplot(1,2,2);
imshow(stego);
title('Stego Image');
 
% Histogram Attack: Display the histograms of cover and stego images for comparison
figure;
subplot(2,1,1);
imhist(cover);
title('Histogram of Cover Image');
subplot(2,1,2);
imhist(stego);
title('Histogram of Stego Image');
```
![image](https://github.com/NANDITHA90/Steganography/assets/85455463/cdc2c11d-2085-468b-8d60-7bde98abe83b)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/80638ac6-fe6a-4588-bced-7bbc72172808)


***

# LAB - 4

## JSTEG

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/f377d0e6-aed0-4a04-8d06-3cd1c3ab8f9b)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/2774c359-30c2-4bb4-a502-552aff1756c6)

![Screenshot 2024-03-14 142217](https://github.com/NANDITHA90/Steganography/assets/85455463/7df8d954-f25e-4854-8c61-643941ba9c95)

![Screenshot 2024-03-14 142227](https://github.com/NANDITHA90/Steganography/assets/85455463/6cced6f8-28ee-47a9-bcbf-c76c0e5d5a1b)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/78a1f5de-a57d-4cc4-a49d-2f0f7e85f5d1)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/e3e5c520-0782-4e4a-9096-044511681189)

***

# LAB - 5

## Check the Maximum Payload `jsteg` can Embed


```
% Read the cover image
coverImage = imread('Itachi_embedded.jpg');

% Determine image dimensions
[height, width, channels] = size(coverImage);

% Calculate color depth (bits per pixel)
colorDepth = channels * 8;

% Calculate payload capacity
payloadCapacity = height * width * colorDepth;

% Display the results
disp(['Image Dimensions: ', num2str(width), 'x', num2str(height)]);
disp(['Color Depth (Bits per Pixel): ', num2str(colorDepth)]);
disp(['Payload Capacity: ', num2str(payloadCapacity), ' bits']);

```

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/125eb830-9f87-4371-99d7-846f3d583605)


***

# LAB - 6

## Calculate the `psnr` for the Stego Image and Perform Visual Attack and Histogram Attack after `jsteg`

```
% Load original and stego images
original_image = imread('Itachi.jpg');
stego_image = imread('Itachi_embedded.jpg');

% Display original and stego images
figure;
subplot(1, 2, 1);
imshow(original_image);
title('Original Image');
subplot(1, 2, 2);
imshow(stego_image);
title('Stego Image');

% Compute PSNR
mse = immse(original_image, stego_image);
max_pixel_value = double(max(original_image(:)));
psnr_value = 10 * log10((max_pixel_value^2) / mse);
fprintf('PSNR between original and stego image: %.2f dB\n', psnr_value);

% Visual Attack
% You can visually inspect the original and stego images and see if there are any noticeable differences.

% Histogram Attack
figure;
subplot(1, 2, 1);
histogram(original_image);
title('Original Image Histogram');
subplot(1, 2, 2);
histogram(stego_image);
title('Stego Image Histogram');

% You can visually compare the histograms of both images to see if there are any significant differences.

```

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/48df7043-884f-4630-ba3d-0b58b85e044c)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/84625e49-39cb-41e3-b831-359c59bab231)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/9056493c-44b6-4710-83ec-2e5451ebc198)


> In Kali :

> ![image](https://github.com/NANDITHA90/Steganography/assets/85455463/0ca7bddb-a91a-4b09-9dae-74b2a4b5b860)

> ![image](https://github.com/NANDITHA90/Steganography/assets/85455463/cca3049c-cb84-483d-a51c-21bd844588dc)

> ![Screenshot 2024-03-14 210127](https://github.com/NANDITHA90/Steganography/assets/85455463/89ae8c81-ce56-40cf-88ed-d7c7e4613329)

> ![Screenshot 2024-03-14 210326](https://github.com/NANDITHA90/Steganography/assets/85455463/684d5c06-ceba-40b0-8e8c-8abb43783aa8)


***

# Lab

## Maximum Payload JSTEG can Embed

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/c5179f4e-6a0d-4f96-84bb-5d440afe9b62)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/4c5e3a5f-bdb9-4e17-ab35-e80aa8af0163)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/a70a1d99-9210-48df-8c41-e65184072373)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/6b6d31e4-f34f-43ba-aba3-229247843a1a)

### PSNR

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/50c4cd6c-fdd4-4d47-be26-5497b4d8b76f)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/e6344743-6803-4270-9ac1-ef22ed4eaa65)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/d84380a1-b759-4bf9-9041-bba8105a2d3b)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/6563b24d-41ca-4291-856f-c0be208a24d0)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/cc079f9b-a14a-41b7-95a1-134c8581e4e8)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/11ec2a7c-1e6b-43f2-b2d0-dc1e1ebb5d57)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/3e3f3985-3de2-4c1f-94a0-5169296e1489)

![image](https://github.com/NANDITHA90/Steganography/assets/85455463/96d2ed7c-b48a-433c-bbf3-1db254e43c98)

***




















































