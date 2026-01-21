# 🚀 Optimizing MobileNetV3 Architecture Using RISC-V

## 📌 Project Overview
This project focuses on implementing and optimizing the **MobileNetV3** deep learning architecture on a **RISC-V–based embedded platform** using a complete **software–hardware co-design approach**. The objective is to enable **low-power, efficient edge-AI inference** on resource-constrained hardware.

The MobileNetV3 forward pass is implemented in **C**, verified using the **SPIKE RISC-V simulator**, and deployed on the **NEORV32 RISC-V soft-core processor** running on the **ARTY A7 FPGA**. Due to limited on-chip memory, the model is partitioned into **hardware-friendly blocks**, enabling successful FPGA execution.

---

## 🎯 Objectives
- Implement MobileNetV3 forward pass in C for RISC-V
- Verify correctness using SPIKE RISC-V simulator
- Deploy on NEORV32 RISC-V processor
- Enable block-wise execution to overcome memory constraints
- Validate FPGA outputs against software simulation

---

## 🧠 Key Features
- Software–hardware co-design methodology  
- Block-wise MobileNetV3 execution  
- Depthwise & pointwise convolutions  
- Inverted Residual Blocks (IRB)  
- Squeeze-and-Excitation and h-swish activation  
- UART-based hardware output verification  
- Low-power and resource-efficient FPGA design  

---

## 🏗️ System Flow
1. Image preprocessing using Python (one-time)
2. MobileNetV3 forward pass implemented in C
3. Software validation using SPIKE simulator
4. Hardware deployment on NEORV32 (ARTY A7 FPGA)
5. Block-wise execution with UART-based verification

---

## 🔧 Hardware & Software Used

### Hardware
- ARTY A7 FPGA
- NEORV32 RISC-V Soft-Core Processor

### Software & Tools
- C Programming
- Python (Image preprocessing)
- SPIKE RISC-V Simulator
- Xilinx Vivado Design Suite
- Cutecom (UART terminal)

---

## 📊 Results
- Correct block-wise execution on FPGA
- Hardware outputs closely match SPIKE simulation
- Low FPGA resource utilization
- Power-efficient execution suitable for edge devices
- Timing constraints met with no violations

---

## 📈 Performance Highlights
- No custom hardware accelerators used
- Efficient execution on scalar RISC-V core
- Low LUT, BRAM, and DSP usage
- Scalable and modular design

---

## 🔮 Future Scope
- Full MobileNetV3 deployment on higher-capacity FPGA
- ASIC-based implementation for improved power efficiency
- Fixed-point or mixed-precision optimization
- Integration of RISC-V vector or AI accelerators
- Deployment in real-world edge-AI applications

---

## 👩‍💻 Team Members
- Sandhya K Nayak  
- Spoorti Prabhakar Hubballi  
- Tejashwini V B  
- **Uma G**

---

## 🏫 Academic Details
- Degree: Bachelor of Engineering (ECE)
- Institution: Bangalore Institute of Technology
- University: Visvesvaraya Technological University
- Academic Year: 2025–2026
# Software-hardware-co-design
