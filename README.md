# n8n Medical Support System Workflows

Multilingual medical support system built with n8n and Bright Data for the Real-Time AI Agents Challenge.

## 🏥 What This Solves

This system addresses the critical language barrier in healthcare for non-English speaking patients in Los Angeles, where 54% of residents speak a language other than English at home.

## 📁 Workflows

1. **01-getBrightData.json** 
   - Collects real-time pharmacy and parking data every 24 hours using Bright Data API
   - Stores data in Google Sheets for quick access

2. **02-bookingbyCalendly-last2.json** 
   - Processes Calendly appointments 
   - Translates patient symptoms from Japanese/Spanish to medical English
   - Sends bilingual confirmation emails with local pharmacy information

3. **03-PharmacyChat-last.json** 
   - AI-powered chat support in multiple languages
   - Provides medication recommendations
   - Shows nearby pharmacies with real-time data
   - Seamless appointment booking integration

## 🚀 Setup Instructions

1. Import JSON files into n8n
2. Configure credentials:
   - Replace `YOUR_CREDENTIAL_ID` with your actual credential IDs
   - Replace `YOUR_BRIGHT_DATA_API_KEY` with your Bright Data API key
   - Replace `YOUR_SPREADSHEET_ID` with your Google Sheets ID
   - Replace `YOUR_DATASET_ID` with your Bright Data dataset ID

## ✨ Key Features

- 🌐 **Multilingual Support**: Automatic translation between Japanese, Spanish, and English
- 📍 **Real-time Local Data**: Live pharmacy and parking information via Bright Data
- 💬 **24/7 AI Chat**: Intelligent symptom analysis and medication recommendations
- 📧 **Smart Email System**: Bilingual appointment confirmations with all necessary information
- 🏥 **Healthcare Bridge**: Patients show the email to doctors - no language skills needed

## 🛠 Technologies Used

- **n8n**: Workflow automation and orchestration
- **Bright Data**: Real-time web data collection
- **Google Gemini**: AI-powered translation and chat
- **Calendly**: Appointment scheduling
- **Google Sheets**: Data storage

## 📝 License

MIT

---

Built with ❤️ for the diverse LA community as part of the [n8n x Bright Data Challenge](https://dev.to/challenges/brightdata-n8n-2025-08-13)
