# EDA with Redis Streams — ARSW

Demonstration of Event-Driven Architecture using Redis Streams with independent consumer groups, consumer crash simulation, and recovery with XCLAIM.

---

## Key Concepts

| Concept | Description |
|---|---|
| **Stream** | Persistent event channel in Redis |
| **Consumer Group** | Group that consumes the stream with an independent offset |
| **PEL** | List of delivered messages not yet acknowledged with XACK |
| **XACK** | Confirms successful processing of a message |
| **XCLAIM** | Recovers pending messages after a consumer crash |

---

## Step 1 — Start Redis

```bash
docker run --name redis-eda -p 6379:6379 -d redis:7
docker exec -it redis-eda redis-cli
```

---

## Step 2 — Create consumer groups

```
DEL banco.transferencias
XGROUP CREATE banco.transferencias fraude-group $ MKSTREAM
XGROUP CREATE banco.transferencias notif-group $ MKSTREAM
XGROUP CREATE banco.transferencias auditoria-group $ MKSTREAM
```

---

## Step 3 — Publish events with XADD

```
XADD banco.transferencias * eventType TransferenciaCreada transferId tr-987 from cta-101 to cta-202 amount 150000 currency COP
XADD banco.transferencias * eventType TransferenciaCreada transferId tr-988 from cta-303 to cta-404 amount 75000 currency COP
XRANGE banco.transferencias - +
```

---

## Step 4 — fraude-group reads and acknowledges

```
XREADGROUP GROUP fraude-group consumidor-1 COUNT 2 STREAMS banco.transferencias >
XACK banco.transferencias fraude-group 1782455218284-0
XACK banco.transferencias fraude-group 1782455218285-0
```

---

## Step 5 — notif-group: consumer crashes before XACK

```
XREADGROUP GROUP notif-group consumidor-1 COUNT 1 STREAMS banco.transferencias >
```

The consumer crashes without sending XACK — the message stays pending.

```
XPENDING banco.transferencias notif-group - + 10
```

---

## Step 6 — auditoria-group stores the events

```
XREADGROUP GROUP auditoria-group auditor-1 COUNT 2 STREAMS banco.transferencias >
XACK banco.transferencias auditoria-group 1782455218284-0
XACK banco.transferencias auditoria-group 1782455218285-0
```

---

## Step 7 — Recovery with XCLAIM

A second consumer reclaims the pending message:

```
XCLAIM banco.transferencias notif-group consumidor-2 0 1782455218284-0
XACK banco.transferencias notif-group 1782455218284-0
```

Final check — no group should have pending messages:

```
XPENDING banco.transferencias notif-group - + 10
XINFO GROUPS banco.transferencias
```

---

## Verification

### Start Redis
![start redis](docs/Levantar%20redis.png)

### Create consumer groups
![create groups](docs/CreateGroups.png)

### Publish events with XADD
![publish events](docs/PublicEvent.png)

### XRANGE — view events in the stream
![see events](docs/SeeEvents.png)

### fraude-group — XREADGROUP and XACK
![fraude group](docs/FraudeGroup.png)

### notif-group — crash without XACK
![noti group](docs/Notigroup.png)

### XPENDING — pending message
![pending](docs/Pending.png)

### auditoria-group — XREADGROUP
![auditoria](docs/Auditory.png)

### auditoria-group — XACK
![auditoria ack](docs/Aditory2.png)

### Recovery with XCLAIM
![xclaim](docs/XClaim.png)

### Final state with XINFO GROUPS
![final verification](docs/VerifiacationFinal.png)
