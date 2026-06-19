# Budget Beast: Minecraft Homelab Optimization

This repository contains the configuration blueprint and documentation for running a high-performance, containerized Minecraft server on heavily resource-constrained, decade-old hardware. 

The core philosophy of this project is sustainability and optimization: proving that you don't need expensive modern hardware to host a stable server if you configure your infrastructure correctly.

## 🎯 My Project Goals
* **Hardware Lifecycle Extension:** Reusing and repurposing old, decommissioned hardware rather than letting it become e-waste.
* **Performance Optimization:** Eliminating server tick lag and preventing disk thrashing on a legacy, slow mechanical hard drive.
* **Efficiency:** Minimizing operating system overhead to squeeze out maximum hardware performance.

## 📊 Performance Metrics (Under Player Load)
* **Server Performance:** Stable 20 TPS 
* **CPU Usage:** Maximum reached 60% CPU usage (idles around 10%)
* **Processor Temperature:** Under 40°C

## 🛠️ The Hardware Stack
* **CPU:** Intel Core i5-2400 (4 Cores, 4 Threads)
* **RAM:** 8GB DDR3 1033MHz
* **Storage:** 1x Legacy Mechanical HDD
* **GPU:** None. The physical GPU was removed to maximize energy efficiency and sustainability.
* **OS:** Ubuntu Server (Headless)

## 📦 How It Works
It is deployed using modern Docker Compose V2 specs (`compose.yaml`). By utilizing lightweight containerization, stripping out OS background overhead, and tuning the environment variables, the system handles active players perfectly without lagging the server tick rate.

## 📝 Acknowledgments
> **Note:** Special thanks to [itzg](https://github.com/itzg) for maintaining the incredible open-source Minecraft Docker image that makes this project possible.

## 📄 License
This project is open-source and available under the MIT License.
