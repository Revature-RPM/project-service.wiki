Listed below are the available endpoints for the `auth-service`

### Retrieve all projects (requires a valid JWT)
 * [GET] "/projects/"

### Retrieve project by ID (requires a valid JWT)
 * [GET] "/projects/id/{id}"

### Retrieve projects by name (requires a valid JWT)
 * [GET] "/projects/name/{name}"

### Retrieve projects by batch (requires a valid JWT)
 * [GET] "/projects/batch/{batches}"

### Retrieve projects by status (requires a valid JWT)
 * [GET] "/projects/status/{status}"

### Add a project (requires a valid JWT):
 * [POST] "/projects/"

### Update project info (requires a valid JWT)
 * [PUT] "/projects/{id}"

### Delete a project (requires a valid JWT)
 * [DELETE] "/projects/id/{id}"