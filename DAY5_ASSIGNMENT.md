# DAY 5 ASSIGNMENT

**Name:** Mahamud Abdi

---

# Exercise A: User Manual Procedure

## Creating a Python Virtual Environment and Installing a Package

### Prerequisites

Before starting this procedure, make sure you have:

* A Windows computer.
* Python 3 installed.
* PowerShell available.
* An internet connection.
* Basic knowledge of using folders and typing commands.

### Procedure

#### Step 1: Open PowerShell

Open **Windows PowerShell** from the Start menu.

**Expected result:**
A PowerShell window opens and displays a command prompt where commands can be entered.

#### Step 2: Create a Project Folder

Create a folder named `task_project`.

**Command:**

```powershell
mkdir task_project
```

**Expected result:**
A new folder called `task_project` is created in the current location.

#### Step 3: Enter the Project Folder

Move into the newly created folder.

**Command:**

```powershell
cd task_project
```

**Expected result:**
The PowerShell prompt shows that the current working directory is `task_project`.

#### Step 4: Create a Virtual Environment

Create a virtual environment called `env`.

**Command:**

```powershell
python -m venv env
```

**Expected result:**
A folder named `env` is created inside the `task_project` folder.

#### Step 5: Activate the Virtual Environment

Activate the newly created environment.

**Command:**

```powershell
.\env\Scripts\Activate.ps1
```

**Expected result:**
`(env)` appears at the beginning of the PowerShell prompt. This confirms that the virtual environment is active.

#### Step 6: Install the Requests Package

Install the Python `requests` package.

**Command:**

```powershell
pip install requests
```

**Expected result:**
The `requests` package and its dependencies are downloaded and installed into the active virtual environment.

#### Step 7: Verify the Installation

Display the installed packages.

**Command:**

```powershell
pip list
```

**Expected result:**
PowerShell displays a list of installed Python packages, and `requests` appears in the list.

#### Step 8: Deactivate the Virtual Environment

When finished, deactivate the virtual environment.

**Command:**

```powershell
deactivate
```

**Expected result:**
The `(env)` text disappears from the PowerShell prompt, showing that the virtual environment has been deactivated.

### Screenshot Evidence

A screenshot should be taken after running the `pip list` command. The screenshot should clearly show the PowerShell window and the installed `requests` package.

This screenshot provides evidence that the virtual environment was created successfully and that the package was installed correctly.

### Troubleshooting

#### Problem: PowerShell Does Not Allow the Environment to Activate

Sometimes Windows PowerShell prevents the activation script from running because script execution is restricted.

#### Solution

Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the virtual environment again:

```powershell
.\env\Scripts\Activate.ps1
```

**Expected result:**
`(env)` appears at the beginning of the PowerShell prompt, confirming that the virtual environment is active.

---

# Exercise B: API Reference Entry

## Create a New Task

### Endpoint

**HTTP Method:** `POST`

**Endpoint:** `/api/v1/projects/{project_id}/tasks`

### Description

This endpoint is used to create a new task inside an existing project management system.

An authenticated user can provide the task title, description, assigned user, due date, and priority. If the request is valid, the system creates the task and returns information about the newly created task.

### Path Parameter

#### `project_id`

* **Data type:** Integer
* **Required:** Yes
* **Description:** Identifies the project where the new task will be created.

### Request Body Parameters

#### `title`

* **Data type:** String
* **Required:** Yes
* **Description:** The name or title of the task.

#### `description`

* **Data type:** String
* **Required:** No
* **Description:** Provides additional information about the task.

#### `assignee_id`

* **Data type:** Integer
* **Required:** Yes
* **Description:** Identifies the user responsible for completing the task.

#### `due_date`

* **Data type:** String
* **Required:** Yes
* **Format:** `YYYY-MM-DD`
* **Description:** Specifies the deadline for completing the task.

#### `priority`

* **Data type:** String
* **Required:** Yes
* **Allowed values:** `low`, `medium`, `high`
* **Description:** Specifies the importance level of the task.

### Request Headers

#### Authorization

* **Required:** Yes
* **Description:** Contains the authentication token used to verify the user.
* **Format:** `Bearer <access_token>`

#### Content-Type

* **Required:** Yes
* **Description:** Indicates that the request body contains JSON.
* **Value:** `application/json`

### HTTP Response Codes

#### 201 Created

The task was successfully created. The response contains information about the newly created task.

#### 400 Bad Request

The request contains invalid information or is missing required fields.

#### 401 Unauthorized

The request does not contain a valid authentication token.

#### 403 Forbidden

The user is authenticated but does not have permission to create a task in the selected project.

#### 404 Not Found

The specified project or assigned user could not be found.

#### 409 Conflict

The request conflicts with existing information and cannot be completed.

#### 500 Internal Server Error

The server encountered an unexpected problem while processing the request.

### Example Request

The following example creates a high-priority task in project `42` and assigns it to user `207`.

**HTTP Request:**

```http
POST /api/v1/projects/42/tasks
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "title": "Prepare project presentation",
  "description": "Prepare the slides and supporting material for the final project presentation.",
  "assignee_id": 207,
  "due_date": "2026-09-12",
  "priority": "high"
}
```

### Example Successful Response

If the task is created successfully, the server returns `201 Created`.

**Response:**

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

**Response Body:**

```json
{
  "id": 741,
  "project_id": 42,
  "title": "Prepare project presentation",
  "description": "Prepare the slides and supporting material for the final project presentation.",
  "assignee_id": 207,
  "due_date": "2026-09-12",
  "priority": "high",
  "status": "open",
  "created_at": "2026-08-22T16:20:00Z"
}
```

The response confirms that the task was successfully created. The `id` value provides the unique identifier of the new task.

### Notes

* The `project_id` must refer to an existing project.
* The `assignee_id` must refer to an existing user.
* The `due_date` must use the `YYYY-MM-DD` format.
* The `priority` must be either `low`, `medium`, or `high`.
* The `description` field is optional.
* A valid authentication token must be included with the request.
