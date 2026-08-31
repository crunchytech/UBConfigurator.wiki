# 📘 Tracking Group IP Sheet Generator Documentation

## Overview

This tool is used to generate Excel and CSV files based on configured **lane groups** for a given project. It is designed for two main roles:

- **Engineering** – Responsible for designing the lane group configurations and generating templates.
- **Production** – Uses the engineering templates to assign IP information and generate deployment files.

The tool can be found at https://crunchytech.github.io/UBConfigurator/

---

## 👷 Engineering Workflow

### 1. **Define Project Configuration**

- Enter the **Project Code**
- Ignore all IP information (e.g., Gateway, DNS, starting IP)

### 2. **Create Tracking Groups**

- Use the dropdown to select the configuration for the tracking group in your design. 
- Label the tracking group according to your design
- Identify the lane numbers for the tracking group (this should match the lane numbers of the bowling center)
- Check the **Support Option** if it's included in the design
- Click the add tracking group button to add it to your design
- Repeat (2) for all tracking groups in the design

### 3. **Save and Share Template**

- Click save template to generate the template for your design
- Share the template with the production team

---

## 🏭 Production Workflow

### 1. **Load Engineering Template**

- Click the **Choose File** button to load a pre-configured template from the Engineering team

### 2. **Assign IP Ranges**

- Fill in:
  - Starting IP Address
  - Subnet Mask
  - Gateway IP
  - Optional DNS Server

### 3. **Generate IP Sheet**

- Click the Generate IP Sheet button
> NOTE: If the client provides their own IP device assignments you will have to update both this generated file and the (4. Server Config File) 

#### ✅ **Excel File (LaneGroups-IPSheet.xlsx)**

Includes:
- Project Code
- Gateway IP
- DNS (if provided)
- List of all devices by lane group
- Automatically incremented IP addresses
- Empty MAC address column
- Device naming conventions like:
  - `ProjectorA-1`, `ProjectorB-2`
  - `RenderPC-A-1`, `PDU-B-1`, etc.
- Alternate shaded rows for readability
- Spacing between lane groups
### 4. **Generate Server Config File**

- Click the **Generate Server Config File** button

> NOTE: If the client provides their own IP device assignments you will have to update both this generated file and the (3. IP Sheet) 


#### ✅ **CSV File (InstallConfig.csv)**