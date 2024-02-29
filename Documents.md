# PlaySho App Component Overview

## Introduction
PlaySho is an app built on Kotlin that transforms the movie night experience using advanced technologies, like Socket.IO, end to end encryption, hybrid encryption and ExoPlayer. Its main goal is to create a cinema setting where users can watch a video together in sync no matter where they are.

By utilizing Socket.IO PlaySho allows real time communication between users to synchronize video playback seamlessly and foster a sense of unity among viewers. Additionally the use of end to end encryption ensures user data and communications are private and secure building trust in the platform.

Hybrid encryption methods add a layer of security by combining asymmetric encryption techniques to protect sensitive information shared within the app.

With ExoPlayer at its core PlaySho offers a captivating multimedia experience with video playback on devices and platforms. Its cross platform compatibility allows users to enjoy movie nights without limitations, on devices, tablets or desktop computers.
Moreover PlaySho provides movie theaters enabling users to customize their settings according to their liking and establish a setting that enhances the enjoyment of watching movies. Through bringing people across distances and enabling shared entertainment PlaySho seeks to transform how users interact and bond with their friends and family during movie gatherings.


## Pages

### 1. Splash

* **Account Handling:**

In case of an existing account, the app logs in with the first one found and initializes the SocketManager.

On the other hand, if there are no accounts, a new device is created and its necessary details saved locally.

* **Device Generation:**

When making a request to generate a device, it creates a new RSA key pair for encryption purposes.

Then this information about the device including Device’s Secret, Public Key, FCM Token, Brand Name, Model Name, Manufacturer Name, OS Version Number, App Version Code and so on is sent to server.

A successful response generates another local account and storage of authentication tokens and keys.
 
