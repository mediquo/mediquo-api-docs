# List Appointment Consultants

Lists the professionals assigned to the authenticated organization as appointment consultants, together with the speciality they attend for it.

## Request

**Method:** `GET`

**URL:** `https://sdk.mediquo.com/v1/appointments/consultants`

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `x-api-key` | Yes | API key of an API v1 organization |
| `x-secret-key` | Yes | Secret key of the same organization |
| `Accept` | Recommended | Set to `application/json` |

This endpoint takes no query parameters and no body.

## Rules

- Only the consultants of the authenticated organization are returned.
- There is one entry per professional and speciality assignment: a professional assigned to the organization with two specialities appears twice, once with each `speciality.id`.
- The list is not paginated and its order is not guaranteed.
- An organization without consultants gets `200` with an empty `data` array.

## Responses

### `200 OK`

```json
{
  "data": [
    {
      "id": "a1b2c3d4e5f6",
      "name": "Laura Martínez",
      "collegiate_number": "282812345",
      "tax_id": "12345678Z",
      "avatar": "https://marqueting.mediquo.com/avatars/user_placeholder.png",
      "speciality": {
        "id": 3
      }
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data` | `array` | Appointment consultants of the organization |
| `data[].id` | `string` | Professional hash |
| `data[].name` | `string` | Professional's full name |
| `data[].collegiate_number` | `string \| null` | Professional's collegiate number |
| `data[].tax_id` | `string \| null` | Professional's billing tax ID |
| `data[].avatar` | `string` | Avatar URL. Professionals without their own picture get the default avatar |
| `data[].speciality` | `object` | Speciality the professional attends for the organization |
| `data[].speciality.id` | `integer` | Speciality ID |

### Errors

| Status | Condition |
|--------|-----------|
| `401 Unauthorized` | Missing or invalid organization keys, or the organization does not use API v1 |

```json
{
  "message": "Unauthorized"
}
```

## Example

```bash
curl -X GET "https://sdk.mediquo.com/v1/appointments/consultants" \
  -H "Accept: application/json" \
  -H "x-api-key: <your-api-key>" \
  -H "x-secret-key: <your-secret-key>"
```
