# PyTorch Mini Tutorial

This notebook provides a concise and practical introduction to **PyTorch**, designed for students working in **Reinforcement Learning (RL)**. The goal is to demonstrate the essential workflow of building and training neural networks—fundamental skills used throughout modern RL algorithms.

---

## 📌 What This Notebook Is About

This notebook walks through the core components of PyTorch, including:

- Creating and working with **tensors**
- Visualizing data with **Matplotlib**
- Building a simple **neural network**
- Implementing a basic **training loop**
- Structuring models using **object-oriented programming** with `nn.Module`

Although the examples use simple regression, the workflow directly extends to RL tasks such as value function approximation, policy networks, and actor–critic models.

---

## 🎯 Main Purposes of the Notebook

- Introduce the basics of **PyTorch**
- Show how to handle data using tensors
- Demonstrate how to construct neural networks
- Implement gradient-based training and backpropagation
- Prepare the reader for using PyTorch in **Reinforcement Learning for Control**

---

## 🧩 Notebook Structure

### 1. What is PyTorch?
A brief explanation of PyTorch as:
- A GPU-accelerated alternative to NumPy  
- An automatic differentiation library essential for deep learning  

---

### 2. Creating Tensors & Plotting Data
- Creating tensors  
- Converting tensors to NumPy  
- Visualizing data with Matplotlib  

---

### 3. Building a Neural Network (Sequential API)
- Using `nn.Linear` and activation functions  
- Running a forward pass  
- Plotting predictions vs. the original data  

---

### 4. Training Loop
Includes:
- Defining the loss function (`nn.MSELoss`)
- Setting up an optimizer (SGD)
- Forward pass → loss → backpropagation → parameter update
- Monitoring the loss during training  

---

### 5. Neural Network Using OOP (`nn.Module`)
- Creating a custom model class  
- Implementing the `forward()` method  
- Training the model using the same loop as before  

---

## ✔ Why This Notebook Matters for RL in Control

Reinforcement Learning uses neural networks to approximate:
- Value functions  
- Policies  

This tutorial provides the minimal PyTorch foundation needed before moving on to full RL algorithms such as REINFORCE, Actor–Critic, and DQN.

---