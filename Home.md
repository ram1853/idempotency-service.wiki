# Idempotency Service

## Overview
This is an independent service used to ensure idempotency for critical requests, preventing duplicate requests and enabling safe retries. For example, payments and order placements.

---

## How to use it?
The client is expected to use two endpoints in the following sequence:

* Before making any business-specific request (e.g., payments), call the `/idempotency/reserve` endpoint with an **Idempotency-Key** header in the format *namespace:key*, for example, *my-ecommerce-app:1234*. If the response indicates "PROCEED," you may continue with the business request. Any response other than "PROCEED" means the request has already been placed or is currently in progress. Since this is a POST request, a body is required.

* Once the business request is completed, the client should call the `/idempotency/complete` endpoint with the same **Idempotency-Key** and the same body used in the reserve request. If the response indicates "COMPLETED," it logically marks the end of the request. Any response other than "COMPLETED" means either the reserve endpoint was not called first or the complete request was not made within the allowed time (by default, clients are expected to call the complete endpoint within 20 seconds of the reserve endpoint).

> Note that this service only checks for the presence of the Idempotency-Key and request body, and does not validate their formats. Clients must ensure they follow the defined formats, or they may encounter unexpected behavior.
> For more details, please refer to the API specifications.

---

## High level architecture diagram

<img width="2049" height="560" alt="idempotency_service_v2" src="https://github.com/user-attachments/assets/1630b8f1-7769-4b52-897a-fe7279c513a6" />


---

## /idempotency/reserve endpoint sequence diagram

<img width="1785" height="940" alt="sequence-reserve" src="https://github.com/user-attachments/assets/d67863b1-2235-4344-bbad-cd931dc53276" />

---

## /idempotency/complete endpoint sequence diagram

<img width="1785" height="940" alt="sequence-complete" src="https://github.com/user-attachments/assets/11a589d0-fa70-4d51-bdde-f6f07ac99e8d" />

---

### Future enhancements:
- [ ] Flexible and configurable time interval between the reserve and complete endpoints for different clients.


