# Security & Performance Review Report

This document highlights identified security vulnerabilities and performance issues in the current codebase, along with brief descriptions of their impact.

---

## 1. SQL Injection Risk in Search Parameter
![alt text](image-1.png)
The `search` parameter is directly interpolated into a raw SQL query, making the application vulnerable to SQL injection attacks. An attacker could manipulate the query to bypass filters and potentially access or modify sensitive data.

**Impact:**
- Data leakage
- Unauthorized data access
- Potential database manipulation

---

## 2. Unauthorized Access in Order Controller
![alt text](image-2.png)
The `Order` controller uses `Order.all` and directly fetches records using `Order.find(params[:id])` without verifying ownership via `current_user`.

**Impact:**
- Any authenticated user can view all orders
- Users can access or cancel other users' orders
- Exposure of sensitive data (payment details, confirmation numbers, amounts)

---

## 3. Role Escalation via Register Parameters

The `register_params` method permits the `role` field during user registration, allowing users to assign themselves privileged roles such as `admin` or `organizer`.

**Impact:**
- Privilege escalation
- Unauthorized admin access
- Security bypass of role-based restrictions

---

## 4. Race Condition in Ticket Reservation

The `reserve_tickets` method uses a read-then-write flow without database locking, leading to race conditions under concurrent requests.

**Impact:**
- Overselling of tickets
- Inconsistent ticket availability
- Data integrity issues under high concurrency

---

## 5. User Enumeration via Login Errors

The login endpoint returns different error messages for invalid email and invalid password scenarios. This enables attackers to determine valid email addresses in the system.

**Impact:**
- User enumeration vulnerability
- Increased risk of brute-force attacks
- Reduced authentication security

---

## 6. Missing Authorization in Event Update & Destroy

The `update` and `destroy` actions fetch events directly without verifying ownership or applying role-based access control.

**Impact:**
- Any authenticated user can modify or delete events
- Lack of authorization enforcement
- Potential data manipulation by unauthorized users

---

## 7. N+1 Query Performance Issue in Events Index

The `events index` action accesses associated records (`user`, `ticket_tiers`) inside iteration over events, causing multiple database queries per record.

**Impact:**
- Increased database load
- Poor API performance
- Scalability issues under large datasets

---

# Recommendations

- Use parameterized queries / ActiveRecord bindings for all inputs
- Enforce ownership checks using `current_user`
- Remove `role` from permitted registration parameters
- Add database locking or atomic updates for ticket reservations
- Standardize authentication error messages
- Implement proper authorization layer (Pundit/CanCanCan)
- Use `includes` or `eager_load` to prevent N+1 queries

---

# Conclusion

The above issues include both security vulnerabilities and performance inefficiencies. Addressing them will significantly improve the application's security posture, data integrity, and scalability.