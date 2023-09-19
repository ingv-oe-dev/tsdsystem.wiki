# Welcome to the TSDSystem wiki!

## Introduction
The TSDSystem born at INGV Osservatorio Etneo (https://www.ct.ingv.it/) to organize different data sources, such as volcanological, geophysical, and geochemical data collected among the study of volcanic activity. Given that numerous research organizations and observatories gather extensive amounts of data from sensor networks, it is crucial to establish a systematic approach to organize and share this information for volcano research and monitoring purposes.

## The structure
TSDSystem is a framework designed to facilitate the acquisition and standardization of time series data from various sources within a relational database, while also offering synchronized data visualization. The architecture of TSDSystem follows a multi-layer paradigm, comprising three main components:
1. Loaders
1. Database
1. Business Logic

<p align="center">
<img src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/7c4a4e29-6f7e-4363-9aca-756002d47acf" width="50%">
</p>

### Loaders
The Loaders layer consists of user-developed software applications, scripts, and services specialized in extracting data from custom data sources. This data is then ingested into the database using the TSDSystem REST API. Each data source corresponds to a specific geospatial location and one or more stations, with their information stored in a relational manner.

### Database
The Database layer relies on a PostGreSQL RDBMS (Relational Database Management System), which leverages the TimescaleDB (https://www.timescale.com/)
and PostGIS (http://postgis.net/) extensions for enhanced storage and management of time series and spatial data, respectively.

### Business Logic
The Business Logic layer is implemented through the REST API, along with associated procedures and functions stored in the RDBMS.

## The web interface
### REST API
The TSDSystem REST API simplifies the data acquisition process by enabling sensors/stations equipped with a SIM card or another means of internet connectivity to directly send acquired data to the framework. This data is stored in local memory and transmitted using the HTTP (HyperText Transfer Protocol) network protocol. By utilizing the HTTP standard, the framework supports the development and implementation of modules for interfacing with the service using various programming languages (e.g., Python scripts), utilizing the provided credentials. Authentication and authorization schemes for API usage are based on the utilization of JWT tokens (JSON Web Token - https://jwt.io/).