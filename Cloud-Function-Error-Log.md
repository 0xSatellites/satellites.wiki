## Purpose

This page is for maintaining CF error log so that all members can be familiar with the known error.

## Tamplate
### This is error contents.

**Target**
CF name

**Frequency:**
about 1/day.

**Level:**
1. Not inform all member, not stop system, and not do anything.
2. Not inform all member, not stop system, and do maintenance later.
3. Must inform all member, not stop system, and do maintenance later.
4. Must inform all member, not stop system, and do maintenance immediately.
5. Must inform all member, stop system system, do maintenance immediately.

**Cause:**
Describe when it happens.

## Error Log
### Error: Warning, estimating Firebase Config based on GCLOUD_PROJECT. Initializing firebase-admin may fail.

**target**
all

**Frequency:**
Often

**Level:**
1

**Cause:**
Unknown, it happens when CF is initialized.

### Error: cannot communicate with function. Function invocation was interrupted.
**target**
orderPeriodicUpdatePubSub

**Frequency:**
1-5/day.

**Level:**
1

**Cause:**
Unknown.

### Error: 14 UNAVAILABLE: TCP Read failed
**target**
orderPeriodicUpdatePubSub

**Frequency:**
1-5/day.

**Level:**
1

**Cause:**
Unknown.

### Unhandled error { Error: Request failed with status code 503 at createError
**target**
metadata

**Frequency:**
When MCH is under maintenance.

**Level:**
1

**Cause:**
When MCH is under maintenance, http request fails.

### Request has invalid method. GET & Invalid request IncomingMessage
**target**
metadata

**Frequency:**
1-5/day

**Level:**
1

**Cause:**
Unknown.

### INVALID_ARGUMENT
**target**
api

**Frequency:**
1-5/day

**Level:**
1

**Cause:**
Unknown.

### Error: function execution attempt timed out. Function invocation was interrupted.
**target**
orderPeriodicUpdatePubSub

**Frequency:**
1-5/day.

**Level:**
1

**Cause:**
Unknown.

### Error: 14 UNAVAILABLE: TCP Read failed at Object.exports.createStatusError
**target**
orderPeriodicUpdatePubSub

**Frequency:**
1-5/day.

**Level:**
1

**Cause:**
Unknown.