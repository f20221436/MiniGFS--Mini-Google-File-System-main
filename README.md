# MiniGFS - Mini Google File System

MiniGFS is an educational distributed file system project implemented in Python.
It demonstrates the core ideas behind Google File System style storage:

- Split files into fixed-size chunks
- Store chunks on multiple chunk servers
- Keep metadata in a master node
- Reconstruct full files by reading chunk sequence
- Add basic fault tolerance via replication metadata and replica reads

This repository contains two independent implementations:

- Approach 1: Dynamic registration and heartbeat-driven metadata
- Approach 2: Fixed ports, persistent metadata file, and explicit replica fallback on reads

---

## Contents

1. Project overview
2. Approach 1
3. Approach 2
4. Comparison summary

---

## 1. Project Overview

### 1.1 Key Components

- Client: Sends CREATE, WRITE, READ, APPEND, UPLOAD style operations
- Master: Stores chunk metadata and orchestrates where chunks live
- Chunk Servers: Store chunk data and serve READ/WRITE requests

### 1.2 Core Concepts

- Chunking: Files are divided into smaller fixed-size units for distribution
- Metadata: Master maps chunk IDs to one primary plus replicas
- Replication: Multiple copies improve availability
- Reassembly: Client reads chunks in order and joins data

---

## 2. Approach 1

### 2.1 Files

- Approach1/master_server.py
- Approach1/chunk_server.py
- Approach1/client.py
- Approach1/c1/chunk_server.py
- Approach1/c2/chunk_server.py
- Approach1/example.html

### 2.2 Architecture Diagram

```mermaid
flowchart LR
		C[Client] -->|UPLOAD READ APPEND| M[Master Server :5000]

		S1[Chunk Server A]
		S2[Chunk Server B]
		S3[Chunk Server C]

		S1 -->|REGISTER + HEARTBEAT| M
		S2 -->|REGISTER + HEARTBEAT| M
		S3 -->|REGISTER + HEARTBEAT| M

		C -->|chunk transfer to primary| S1
		C -->|chunk read / append| S2
		C -->|chunk read / append| S3
```

### 2.3 Request Flow

#### Upload Flow

1. Client sends UPLOAD <filename> to master.
2. Master splits file into 1024-byte chunks.
3. Master assigns each chunk:
	 - chunk_id
	 - primary_server
	 - secondary_1
	 - secondary_2
4. Master returns mapping JSON to client.
5. Client sends each chunk to its primary server.
6. Chunk server stores it as chunk_<chunk_id>.txt.

#### Read Flow

1. Client sends READ <filename> to master.
2. Master returns chunk mapping JSON.
3. Client fetches each chunk from primary server in order.
4. Client concatenates chunk data and prints final content.

#### Append Flow

1. Client asks master for file mapping.
2. Client selects the last chunk.
3. Client requests existing chunk data from chunk server.
4. Client appends data until chunk size (1024) is full.
5. Client performs a simple two-step commit message sequence:
	 - canCommit?
	 - doCommit
6. Chunk server writes updated chunk.

#### Heartbeat Flow

1. Chunk server scans local files (chunk_*.txt).
2. Every 10 seconds, sends HEARTBEAT with available chunk IDs.
3. Master refreshes server-to-chunk mappings.

### 2.4 Design Decisions

- Dynamic chunk server registration:
	Server addresses are discovered at runtime using REGISTER.
- Heartbeat-based liveness and metadata refresh:
	Server chunk inventory is periodically synchronized with master.
- In-memory metadata on master:
	Simpler and faster for prototype, no persistence required.
- Random server port startup:
	Easy to run many local instances without manual port assignment.
- Chunk size of 1024 bytes:
	Small enough for demonstration and interactive testing.
- Client-driven data transfer:
	Master returns placement, client talks directly to chunk servers.

### 2.5 Current Behavior Notes

- Replicas are tracked in mapping but upload path primarily writes to designated primary.
- Append currently updates existing last chunk content but does not fully handle overflow into new chunks in this approach.

---

## 3. Approach 2

### 3.1 Files

- Approach2/master.py
- Approach2/chunk_server.py
- Approach2/client.py
- Approach2/metadata.json
- Approach2/chunk_storage/

### 3.2 Architecture Diagram

```mermaid
flowchart LR
		C[Client] -->|CREATE WRITE APPEND READ UPLOAD| M[Master :8000]

		subgraph CS[Chunk Servers]
			S1[8001]
			S2[8002]
			S3[8003]
			S4[8004]
			S5[8005]
		end

		M <-->|chunk mapping metadata| META[(metadata.json)]

		M -->|WRITE chunk + replicas| S1
		M -->|WRITE chunk + replicas| S2
		M -->|WRITE chunk + replicas| S3
		M -->|WRITE chunk + replicas| S4
		M -->|WRITE chunk + replicas| S5

		C -->|READ chunk from available replica| S1
		C -->|READ chunk from available replica| S2
		C -->|READ chunk from available replica| S3
		C -->|READ chunk from available replica| S4
		C -->|READ chunk from available replica| S5
```

### 3.3 Request Flow

#### Create Flow

1. Client sends CREATE <filename>.
2. Master inserts empty file entry into metadata.json.

#### Write / Upload Flow

1. Client sends WRITE or UPLOAD command.
2. Master splits content into 64-byte chunks.
3. For each chunk, master assigns:
	 - one primary server
	 - three replicas (round-robin over ports 8001 to 8005)
4. Master writes chunk data to all assigned servers.
5. Master persists mapping in metadata.json.

#### Read Flow

1. Client sends READ <filename> <byte-range> to master.
2. Master returns chunk to replica-list mapping.
3. Client tries each replica in order until one returns data.
4. Client concatenates all chunk content to reconstruct file.

#### Append Flow

1. Client sends APPEND <filename> <content>.
2. Master checks last chunk size.
3. If space is available, master updates last chunk and replicas.
4. If full, master creates additional chunks and replica mappings.
5. Master updates metadata.json with latest chunk placement.

### 3.4 Design Decisions

- Fixed server topology:
	Chunk servers use predefined ports for predictable local setup.
- Persistent metadata:
	metadata.json survives restarts and allows inspection/debugging.
- Replica-first read fallback in client:
	Improves availability during server failures.
- Deterministic round-robin placement:
	Spreads chunks across servers uniformly without extra scheduling logic.
- Smaller chunk size of 64 bytes:
	Makes chunking and replication behavior easy to observe quickly.
- Local directory per server:
	chunk_storage/chunk_server_N mirrors physical distribution clearly.

### 3.5 Current Behavior Notes

- Metadata structure includes per-file chunk assignments and total_chunks.
- Read path uses replica fallback, which is more fault-tolerant than Approach 1.

---

## 4. Comparison Summary

| Category | Approach 1 | Approach 2 |
|---|---|---|
| Master Port | 5000 | 8000 |
| Chunk Server Discovery | Dynamic REGISTER | Fixed port list |
| Chunk Size | 1024 bytes | 64 bytes |
| Metadata Persistence | In-memory | metadata.json |
| Heartbeat Support | Yes | No explicit heartbeat |
| Replica Read Fallback | Limited | Yes (client retries replicas) |
| Storage Layout | Working directory files | chunk_storage/chunk_server_* |

---

## Recommended Use

- Use Approach 1 if you want to learn dynamic server registration and heartbeat mechanics.
- Use Approach 2 if you want clearer reproducibility, persistent metadata, and simpler fault-tolerant reads.

Both implementations are intentionally compact and educational, not production-ready.