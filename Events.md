## Description
Events are fired off by **IW4MAdmin** instances and consumed by the master.  
This event data is used to feed the global ban system as well as determine trust factor for clients.

## Types
### PenaltyCreated
**Indicates a new penalty has been created for a client**
| Name         | Description                      | Type                     | Note |
|--------------|----------------------------------|--------------------------|------|
| Guid         | Unique identifier of the client  | GUID                     | --   |
| Name         | Name of the client               | String                   | --   |
| IPAddress    | IP Address of the client         | String                   | --   |
| Type         | Type of penalty                  | String                   | --   |
| Game         | Name of game for penalty         | String                   | --   |
| InstanceGuid | Guid of the origin instance      | GUID                     | --   |
| Reason       | Reason for the penalty           | String                   | --   |
| Meta         | Additional meta about the penalty|Dictionary(String, String)| --   |

**/event/penalty**
`POST`

### PenaltyRevoked
**Indicates a previously created penalty has been revoked and is no longer valid**
| Name         | Description                     | Type | Note |
|--------------|---------------------------------|------|------|
| Guid         | Unique identifier of the client | GUID | --   |
| InstanceGuid | Guid of the origin instance     | GUID | --   |

**/event/penalty**
`DELETE`

### TrustFactorChanged
**Indicates a client's trust factor has increased by 1 point**
| Name         | Description                            | Type    | Note |
|--------------|----------------------------------------|---------|------|
| Guid         | Unique identifier of the client        | GUID    | --   |
| InstanceGuid | Guid of the origin instance            | GUID    | --   |
| Amount       | Amount to increase the trust-factor by | Decimal | --   |

**Corresponding Endpoint &mdash; todo**