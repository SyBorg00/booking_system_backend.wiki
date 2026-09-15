<html>
<body>
<!--StartFragment--><h2>1. Overview</h2>
<p>The Booking &amp; Appointment System API uses <strong>Laravel Sanctum</strong> for API token authentication.</p>
<p>Users must authenticate before accessing protected API endpoints. After successful login, the API returns a Sanctum bearer token that must be included in subsequent authenticated requests.</p>
<hr>
<h2>2. Authentication Flow</h2>
<p>The authentication process works as follows:</p>
<ol>
<li>The client sends the user's email and password to the login endpoint.</li>
<li>The API validates the credentials.</li>
<li>The API checks whether the user's account is active.</li>
<li>A Sanctum API token is generated.</li>
<li>The token is returned to the client.</li>
<li>The client includes the token in the <code>Authorization</code> header for protected requests.</li>
</ol>
<hr>
<h2>3. About Login</h2>
<p>Authenticates a user and creates an API access token.</p>
<ul>
<li><strong>Endpoint:</strong> /api/login</li>
<li><strong>HTTP Method:</strong> POST</li>
<li><strong>Authentication:</strong> Not Required
<ul>
<li>This endpoint is publicly accessible as the user does not have a token yet</li>
</ul>
</li>
<li><strong>Request Headers:</strong></li>
</ul>
<p>&lt;aside&gt;<br>
💡</p>
<pre><code class="language-jsx">Accept: application/json 
Content-Type: application/json
</code></pre>
<p>&lt;/aside&gt;</p>
<ul>
<li><strong>Request Body</strong>:</li>
</ul>
<p>&lt;aside&gt;<br>
💡</p>
<pre><code class="language-jsx">{
&quot;email&quot;: &quot;[admin@example.com](&lt;mailto:admin@example.com&gt;)&quot;,
&quot;password&quot;: &quot;password&quot;
}

</code></pre>
<p>&lt;/aside&gt;</p>
<ul>
<li><strong>Parameters:</strong></li>
</ul>
<p>&lt;aside&gt;<br>
💡</p>

Field | Type | Required | Description
-- | -- | -- | --
email | string | yes | User’s registered email address
password | string | yes | User’s account password


<!-- notionvc: e5d65c64-a84b-4e7c-9d43-1c9ef53da138 --><!--EndFragment-->
</body>
</html>## 1. Overview

The Booking & Appointment System API uses **Laravel Sanctum** for API token authentication.

Users must authenticate before accessing protected API endpoints. After successful login, the API returns a Sanctum bearer token that must be included in subsequent authenticated requests.

---

## 2. Authentication Flow

The authentication process works as follows:

1. The client sends the user's email and password to the login endpoint.
2. The API validates the credentials.
3. The API checks whether the user's account is active.
4. A Sanctum API token is generated.
5. The token is returned to the client.
6. The client includes the token in the `Authorization` header for protected requests.

---

## 3. About Login

Authenticates a user and creates an API access token.

- **Endpoint:** /api/login
- **HTTP Method:** POST
- **Authentication:** Not Required
    - This endpoint is publicly accessible as the user does not have a token yet
- **Request Headers:**

<aside>
💡

```jsx
Accept: application/json 
Content-Type: application/json
```

</aside>

- **Request Body**:

<aside>
💡

```jsx
{
"email": "admin@example.com",
"password": "password"
}

```

</aside>

- **Parameters:**

<aside>
💡

| **Field** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| email | string | yes | User’s registered email address |
| password | string | yes | User’s account password |

**Validation:**

- **email** must:
    - be provided
    - be a valid email address
- **password** must:
    - be provided
    - be a string
</aside>

- **Successful Response:**

<aside>
💡

```jsx
{
"message": "Login successful.",
"token": "...",
"user": {
	"id": 1,
	"first_name": "John",
	"last_name": "Doe",
	"email": "admin@example.com",
	"role": "admin"
	}
}

Status: 200 OK
```

</aside>

---

- **Response Fields:**

| Field | Type | Description |
| --- | --- | --- |
| message | string | Login result message |
| token | string | Sanctum API access token |
| [user.id](http://user.id/) | integer | Authenticated user’s ID |
| user.first_name | string | User’s first name |
| user.last_name | string | User’s last name |
| user.email | string | User’s email |
| user.role | string | User’s system role |

The returned token should be stored by the client and used when making authenticated requests.

---

## 4. Error Responses

- **Invalid Credentials:**
    
    If the email does not exist or the supplied password is incorrect, the API returns:
    
    <aside>
    💡
    
    Status: 401 Unauthorized
    
    Response:
    
    ```jsx
    {
    	"message": "Invalid credentials."
    }
    ```
    
    For security reasons, the API does not distinguish between:
    
    - an email that does not exist
    - an incorrect password
    </aside>
    
    Both cases return the same response
    
    ---
    
- **Inactive Account:**
    
    If the user's credentials are valid but the account is inactive, authentication is rejected.
    
    <aside>
    💡
    
    Status: 403 Forbidden
    
    Response:
    
    ```jsx
    {
        "message": "This account is inactive."
    }
    ```
    
    </aside>
    
    An inactive user therefore cannot obtain an API token through the login endpoint.
    
    ---
    
- **Validation Errors:**
    
    If required login fields are missing or invalid, Laravel's request validation rejects the request.
    
    <aside>
    💡
    
    Status: 422 Unprocessable Content
    
    Response:
    
    ```jsx
    { 
    		"message": "The email field is required.",
    	 "errors": { 
    	 "email": [ 
    		 "The email field is required." 
    		 ] 
    	}
    }
    ```
    
    </aside>
    
    The exact validation response may contain errors for one or more fields.
    

---

## 5. Using the Authentication Token

Protected endpoints require the Sanctum token returned by `/api/login`.

Include the token in the request's `Authorization` header:

<aside>
💡

Authorization: Bearer {token} 

Accept: application/json

</aside>

Example:

<aside>
💡

GET /api/user 

Authorization: Bearer 1|example-sanctum-token 

Accept: application/json

</aside>

The token must be included in every request to an endpoint protected by:

```jsx
Route::middleware('auth:sanctum')
```

---

## 6. Current User

Returns information about the currently authenticated user.

- Endpoint
    
    ```jsx
    GET /api/user
    ```
    
- Authentication: Required
- Headers:

```jsx
Accept: application/json
Authorization: Bearer {token}
```

- Successful Response:

```jsx
200 OK
```

The endpoint returns the authenticated user associated with the supplied Sanctum token.

---

## 7. Authentication Status Codes

| Status | Meaning |
| --- | --- |
| `200` | Authentication successful |
| `401` | Authentication failed or user is unauthenticated |
| `403` | User is authenticated but not permitted to perform the action, or account is inactive |
| `422` | Request validation failed |

---

## 8. Security Notes

- Passwords are never returned in API responses.
- API tokens should not be exposed publicly.
- Clients should use HTTPS when communicating with the production API.
- Protected endpoints should always include the Sanctum bearer token.
- Invalid credentials return the same response regardless of whether the email or password was incorrect.
- Inactive accounts cannot authenticate.

---

## 9. Authentication Endpoints

| Method | Endpoint | Authentication | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/login` | Not required | Authenticate user and create token |
| `GET` | `/api/user` | Required | Retrieve authenticated user |