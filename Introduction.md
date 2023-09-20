# Welcome to the TSDSystem wiki!

<p align="center">
<img alt="image" src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/c33f3943-745a-49e1-b3b3-32c270d623f5" width="50%">
</p>

This wiki is intended to support users from installation to the utilization, both as **normal** or **administrator** users.

The current page gives a panoramic view of the framework in order to understand the TSDSystem structure and paradigm, hoping to grant a best utilization of the software through the enabled REST API.

# Introduction
The TSDSystem born at [INGV Osservatorio Etneo](https://www.ct.ingv.it/) to organize different data sources, such as volcanological, geophysical, and geochemical data collected among the study of volcanic activity. 

Given that numerous research organizations and observatories gather extensive amounts of data from sensor networks, it is crucial to establish a systematic approach to organize and share this information for volcano research and monitoring purposes.

<p align="center">
<img src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/4fa46649-1e13-42cc-85bb-8fa1522c0b16" width="50%">
</p>

# The structure
TSDSystem is a framework designed to facilitate the acquisition and standardization of time series data from various sources within a **relational database**, while also offering synchronized data visualization. The architecture of TSDSystem follows a multi-layer paradigm, comprising three main components:
1. Loaders
1. Database
1. Business Logic

<p align="center">
<img src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/7c4a4e29-6f7e-4363-9aca-756002d47acf" width="50%">
</p>

## Loaders
The Loaders layer consists of user-developed software applications, scripts, and services specialized in extracting data from custom data sources. This data is then ingested into the database using the TSDSystem **REST API**. Each data source corresponds to a specific geospatial location and one or more stations, with their information stored in a relational manner.

## Database
The Database layer relies on a [PostGreSQL](https://www.postgresql.org/) RDBMS (Relational Database Management System), which leverages the [TimescaleDB](https://www.timescale.com/) and [PostGIS](http://postgis.net/) extensions for enhanced storage and management of **time series** and **spatial** data, respectively.

## Business Logic
The Business Logic layer is implemented through the REST API, along with associated procedures and functions stored in the RDBMS.

# The web interface
The framework exposes a REST API to perform operations over HTTP (HyperText Transfer Protocol) network protocol.

## REST API
The TSDSystem REST API simplifies the data acquisition process by enabling sensors/stations equipped with a SIM card or another means of internet connectivity to directly send acquired data to the framework. This data is stored in local memory and transmitted using HTTP. By utilizing the HTTP standard, the framework supports the development and implementation of modules for interfacing with the service using various programming languages (e.g., Python scripts), utilizing the provided credentials. 

<p align="center">
<img src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/e6feac5e-5b24-4175-84ad-1e0841dd3b80" width="50%">
</p>

Authentication and authorization schemes for API usage are based on the utilization of [JWT](https://jwt.io/) tokens (JSON Web Token).

<p align="center">
<img src="https://jwt.io/img/logo-asset.svg" width="200px">
</p>

## User interface
The system offers a user-friendly web interface for data management and consultation, including the management of data policies. 

Additionally, an internally enabled [Swagger UI](https://swagger.io/tools/swagger-ui/) is provided to test and document the REST API. 

<p align="center">
<img alt="image" src="https://github.com/ingv-oe-dev/tsdsystem/assets/43577958/7e20719b-9f2c-4c65-ad27-a70962d88786" width="75%">
</p>

# About the software
The source code of the framework is publicly available under the MIT License on GitHub. 

You cand find it at the following repository: https://github.com/ingv-oe-dev/tsdsystem. 

The software is distributed as a [Docker](https://www.docker.com/) container, and it is possible to install a complete version that includes the [Grafana](https://grafana.com/) image. Grafana enables advanced and modern data visualization, such as monitoring dashboards, and allows flexible configuration of rules for alert notifications.