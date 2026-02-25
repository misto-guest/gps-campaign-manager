# GPS Campaign Manager v3.1

GPS spoofing campaign manager with AdsPower integration.

## Features
- GPS spoofing campaign management
- AdsPower browser profile integration
- Real-time status tracking
- Screenshot capture
- RESTful API

## Requirements
- Python 3.14+
- Flask
- AdsPower Global (optional)

## Installation
```bash
pip install -r requirements.txt
python3 gps_campaign_manager_v3_1.py
```

## API Endpoints
- GET /api/campaigns - List campaigns
- POST /api/campaigns - Create campaign
- GET /api/campaigns/{id} - Get campaign
- POST /api/campaigns/{id}/start - Start campaign
- GET /api/adspower/profiles - List AdsPower profiles

## Deployment
- Local: http://localhost:5002
- Railway: https://gps-campaign-manager-production.up.railway.app
