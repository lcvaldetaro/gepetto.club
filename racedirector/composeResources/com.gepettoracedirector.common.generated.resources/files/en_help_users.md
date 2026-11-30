# 🛡️ Users Setup (`Setup -> Users`)

Use the **Users Setup** screen to manage user accounts, passwords, and access roles in the active database.

## User Roles
* **Admin**: Full system access, system settings, and user management.
* **Director**: Manages races, events, heats, and live telemetry.
* **None**: Read-only viewer access.

## Account Fields
* **User ID**: Unique login name (3 to 32 characters, letters, numbers, `.`, `_`, or `-`, no spaces).
* **Password**: Account password (4 to 64 characters).
* **Name**: Display name of the user (1 to 64 characters).
* **Description**: Optional notes about the user.
* **Phone**: Optional contact telephone number.
* **Email**: Optional contact email address.
* **Session Timeout**: Time in hours before saved credentials expire on a remote client (default: 24 hours).

## Actions
* **+ Add User**: Creates a new user account.
* **Edit User**: Changes display name, password, contact data, role, or session timeout.
* **Delete User**: Removes a user account from the database.

---

## 🔒 Security Rules

* **Local Server (Same Device)**:
  - A client running on the same device as the server is an **Admin** automatically.
  - The login button is hidden because admin privileges are active.
* **Remote Clients (Web, Remote Android, Remote Desktop)**:
  - A remote client starts with the **None** role.
  - Click **Sign In** to log in with your credentials.
  - When you log in, the client changes to **Admin** or **Director**.
  - The client stores your credentials until the session timeout expires.
  - Click **Sign Out** to end your session.
* **Change Servers**:
  - Connecting to a different server resets the session and clears cached credentials.

---

## 📋 Menu Access by Role

* **Admin**: Full access to all menus, setups, database management, and user accounts.
* **Director**: Full access to race setup and race control. Cannot open Users Setup or database reset.
* **None (Guest)**: Can only view live telemetry and race history. Setup menus are hidden.

---

## 🖥️ Screen Access Control

* **Race Control (Before Race Start)**:
  - **Admin**: Full setup controls and the database switcher.
  - **Director**: Full setup controls. The database switcher is hidden.
  - **None (Guest)**: Shows a message that no race is running.
* **Race Control (During a Race)**:
  - **Admin and Director**: Full race controls (Pause, Resume, Next Heat, End Race, Export).
  - **None (Guest)**: Read-only live timing and leaderboard displays. Action buttons are hidden.
* **Settings Screen**:
  - **Admin**: Shows Database Management (Export, Import, and Reset).
  - **Director and None**: Database Management is hidden.
