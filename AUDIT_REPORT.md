# IMSys Code Review & Security Audit Report

## 1. Executive Summary

A comprehensive audit of the IMSys application was conducted, covering Infrastructure, Multi-Tenancy, Finance, Network Management, and Frontend Architecture.

**Key Findings:**
- **5 Critical Security Vulnerabilities** identified, including Remote Command Injection, Payment Fraud (C2B), and Cross-Tenant Data Leaks.
- **Frontend Architecture** is suboptimal, effectively disabling Next.js Server Components.
- **Authentication** logic for WebSockets is currently broken due to `httpOnly` cookie restrictions.

## 2. Critical Security Vulnerabilities

### 2.1. Remote Command Injection (Network Management)
- **Location**: `backend/services/routerMonitoringService.js`, function `pingHost`.
- **Description**: The function uses `exec` to run a shell command (`ping`) using `router.ipAddress` as input. This input is not sanitized.
- **Impact**: An attacker with access to add a router can inject arbitrary shell commands (e.g., `; rm -rf /`) to be executed on the server.
- **Recommendation**: Use `execFile` or a library that handles argument escaping, or strictly validate the IP address format before usage.

### 2.2. M-Pesa C2B Payment Injection (Finance)
- **Location**: `backend/services/mpesaService.js`, function `processC2bCallback`.
- **Description**: The endpoint accepts any POST request containing a valid Paybill number and processes it as a successful payment. It lacks verification of the request source.
- **Impact**: Attackers can forge fake payment notifications, crediting user accounts without actual money transfer.
- **Recommendation**: Implement a secret token in the registered Callback URL (e.g., `/api/payments/c2b/callback?secret=YOUR_SECRET`) and verify it, or use IP whitelisting if feasible (less reliable).

### 2.3. Cross-Tenant Data Leak (Multi-Tenancy)
- **Location**: `backend/controllers/invoiceController.js`, function `getInvoiceById`.
- **Description**: The function allows any user with `ADMIN` role to retrieve any invoice by ID, regardless of the tenant it belongs to.
- **Impact**: An administrator from one tenant can view sensitive financial data (invoices) of another tenant.
- **Recommendation**: Enforce a check: `if (invoice.tenant.toString() !== req.user.tenant.toString()) throw new Error('Not authorized');`.

### 2.4. Cross-Tenant SSH Access (Network Management)
- **Location**: `backend/services/terminalService.js`.
- **Description**: The WebSocket handler accepts a `routerId` and opens an SSH connection. It verifies the user is logged in but **does not verify** that the router belongs to the user's tenant.
- **Impact**: A user can access the terminal of a router belonging to another tenant if they know the `routerId`.
- **Recommendation**: Add a check: `if (router.tenant.toString() !== user.tenant.toString()) socket.destroy();`.

### 2.5. SSRF & Internal Network Probing (Infrastructure)
- **Location**: `backend/controllers/mikrotikRouterController.js`, function `testMikrotikConnection`.
- **Description**: The endpoint accepts arbitrary IP and Port to test a connection.
- **Impact**: Server-Side Request Forgery (SSRF). Attackers can scan the internal network of the hosting environment.
- **Recommendation**: Restrict allowed IPs (e.g., disallow private ranges `10.0.0.0/8`, `192.168.0.0/16`, `127.0.0.0/8`) unless explicitly required and authorized.

## 3. Architecture & Code Quality Issues

### 3.1. Broken Frontend Authentication for WebSockets
- **Location**: `frontend/src/components/auth-provider.tsx`.
- **Issue**: The code attempts to read `document.cookie` to get the JWT `token`.
- **Cause**: The backend sets the `token` cookie with `httpOnly: true`, making it inaccessible to client-side JavaScript.
- **Result**: The `token` is always null in the frontend state. Features relying on passing this token (like the Terminal WebSocket) will fail.
- **Fix**: Create a dedicated API endpoint (e.g., `/api/auth/ticket`) that returns a short-lived token for WebSocket connections.

### 3.2. Next.js App Router Misuse
- **Location**: `frontend/src/app/layout.tsx`.
- **Issue**: The root layout is marked with `"use client"`.
- **Result**: The entire application is rendered on the client side, bypassing the performance and SEO benefits of Next.js Server Components.
- **Fix**: Remove `"use client"` from `layout.tsx`. Move providers (`AuthProvider`, etc.) to a separate Client Component wrapper.

### 3.3. Cross-Tenant Invoice Creation
- **Location**: `backend/controllers/invoiceController.js`, function `createInvoice`.
- **Issue**: Admins can create invoices for users in other tenants.
- **Fix**: Verify `mikrotikUser.tenant` matches `req.user.tenant`.

## 4. Summary of Recommendations

1.  **Sanitize Inputs**: Immediately fix the `pingHost` function to prevent command injection.
2.  **Secure Callbacks**: Add secret tokens to M-Pesa callback URLs.
3.  **Enforce Isolation**: Audit all "Get By ID" endpoints in controllers to ensure they check `tenant` ownership.
4.  **Fix Frontend Auth**: Implement a "ticket" system for WebSockets instead of trying to read httpOnly cookies.
5.  **Refactor Layout**: Migrate `layout.tsx` to a Server Component.
