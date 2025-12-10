# Egress Defend

## Solution Information

| |                                                                                                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Publisher** | egress1589289169584                                                                                                                                             |
| **Support Tier** | Partner                                                                                                                                                         |
| **Support Link** | [https://support.knowbe4.com](https://support.knowbe4.com)                                                                                                    |
| **Categories** | domains                                                                                                                                                         |
| **First Published** | 2023-07-27                                                                                                                                                      |
| **Solution Folder** | [https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KnowBe4%20Defend](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KnowBe4%20Defend) |

## Data Connectors

This solution provides **1 data connector(s)**.

### [KnowBe4 Defend](../connectors/knowbe4defendpolling.md)

**Publisher:** KnowBe4

The KnowBe4 Defend audit connector provides the capability to ingest KnowBe4 Defend Data into Microsoft Sentinel.

| | |
|--------------------------|---|
| **Tables Ingested** | `KnowBe4Defend_CL` |
| **Connector Definition Files** | [DefendAPIConnector.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KnowBe4%20Defend/Data%20Connectors/DefendAPIConnector.json) |

[→ View full connector details](../connectors/egressdefendpolling.md)

## Tables Reference

This solution ingests data into **1 table(s)**:

| Table | Used By Connectors |
|-------|-------------------|
| `EgressDefend_CL` | [Egress Defend](../connectors/egressdefendpolling.md) |

[← Back to Solutions Index](../solutions-index.md)
