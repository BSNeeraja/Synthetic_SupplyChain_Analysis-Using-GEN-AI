Synthetic Supply Chain Data Generation Using Generative AI

Project Overview

This project demonstrates the generation and augmentation of synthetic shipment data for an e-commerce supply chain scenario using Generative AI. All steps are implemented in Python, including data creation and realistic pattern simulation.

The project showcases how synthetic data can be used to simulate supply chain operations and test dashboards or pipelines without relying on sensitive real-world data.

Features

Data Generation: Creates daily shipment data for 4 weeks with fields such as:

shipment_date

supplier_id

product_category

destination (Asian ports)

order_quantity

unit_cost

delivery_lead_time_delays

total_order_cost

Data Augmentation: Introduces realistic patterns like fluctuating order quantities and occasional delivery delays.

Secure API Usage: OpenAI API key is hidden, ensuring the notebook can be shared publicly without exposing sensitive credentials.

Prerequisites

Python 3.9 or higher

Install required libraries:

pip install openai pandas matplotlib


Set your OpenAI API key in your environment:

# Windows
setx OPENAI_API_KEY "your_api_key_here"

# macOS/Linux
export OPENAI_API_KEY="your_api_key_here"


The API key is not included in this repository to keep it secure.

Usage

Clone the repository:

git clone https://github.com/BSNeeraja/Synthetic_SupplyChain_Analysis-Using-GEN-AI.git
cd Synthetic_SupplyChain_Analysis-Using-GEN-AI


Activate your virtual environment (optional but recommended):

# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate


Install dependencies:

pip install -r requirements.txt


Run the notebook:

Open Synthetic_Shipment_Analysis.ipynb in Jupyter Notebook, VS Code, or Google Colab.

The notebook generates synthetic shipment data with realistic augmentation patterns.

Project Structure
├── Synthetic_Shipment_Analysis.ipynb  # Notebook with generation & augmentation
├── requirements.txt                    # Python dependencies
├── README.md                           # Project documentation
└── .gitignore                          # Hidden files, e.g., .env
