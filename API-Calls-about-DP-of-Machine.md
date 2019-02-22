# Create New DP in Machine
POST /api/machine/<machine-name>/dp
```json
{
  "name": "<name>",
  "limitsY": [<top>,<bot>]
}
```
OR   
POST /api/dp/
```json
{
  "machine": "<machine-to-add-to>",
  "name": "<name>",
  "limitsY": [<top>,<bot>]
}
```
creates new datapoint in the machine

# Get settings for Data Point of machine
GET /api/dp/
```json
{
   "machine": "<machine>",
   "name": "<requested-name>"
}
```
OR   
GET /api/machine/<machine>/dp/
```json
{
   "machine": "<machine>",
   "name": "<requested-name>"
}
```