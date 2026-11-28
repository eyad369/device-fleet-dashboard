# Device Fleet Dashboard

An Arabic (RTL) web dashboard built with **Streamlit + Plotly** for tracking a fleet of devices: status, efficiency, faults and notes — with fleet-level KPIs at a glance.

## Features

- Fleet overview KPIs (working / broken / maintenance counts, average efficiency)
- Per-device tracking: code, type, operating mode, status, efficiency, fault, notes
- Fully RTL Arabic interface
- Data persisted in a local CSV (`devices.csv`)

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy

See [DEPLOY.md](DEPLOY.md) (Arabic) for free deployment steps on Streamlit Community Cloud.

## Stack

Python · Streamlit · Pandas · Plotly
