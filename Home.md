Welcome to the fil-tools wiki!

We aim to help developers use low-latency, high-throughput datasets backed by Filecoin storage. We propose a system of services and clients that provide familiar interfaces for reading and writing data and configurable settings to sync, store, and cache data on the Filecoin network. 

Our objectives:

- Fast to store and retrieve data from the Filecoin network.
- Familiar to developers who have used IPFS or traditional storage services.
- Easy to adopt, including minimal setup or tutorial steps to start using Filecoin.

## Overview of Concepts

### Filecoin Deal Manager

- A deal manager that abstracts the entire storage deal workflow.
- A zero-config setup that can later be modified based on developer preferences (e.g. miner location).

### Filecoin Repair Manager

- A tool & API to register deals for long-term monitoring.
- A mechanism to create new deals in the place of slashed or expiring deals.

### Filecoin Reputation Index

- An open index of miner data for query and filter.
- A resource for other modules here (and in other projects) to quickly identify miners best suited for a storage request.

### Fast Retrieval API

- An optimized gateway for Filecoin data retrieval.
- Easily links Filecoin with HTTP or IPFS based requests from apps or individuals.

### Project & Collaboration Tools

- Integration with Textile tools to simplify using Filecoin within projects, applications, or teams.
- Shared storage management for projects/teams/apps

### Application Storage

- Integration with Textile Threads to allow projects to provide long-term storage for decentralized databases.

## Get involved

We are looking for use-cases and developer feedback. If you'd like to get involved, [send us an email](mailto:filecoin@textile.io) or [join our Slack channel](https://slack.textile.io).

## Progress updates

#### [January 13](updates/13-jan-20)
