Fishing can be done **4 times a day** by a `POST` request to `/map/fishing.html`
- `POST` data found in original client:
  + `{"fish": "at the age old pond - a frog leaps into water - a deep resonance"}`
- If nothing is catched, server has some internal PHP error. Response then looks like this:
  + `Undefined offset: 0<br />File: map.controller.php<br />Line: 238{"points":0,"status":"OK","item":0,"item_name":null,"userAccountActive":false}`
- Otherwise it's just JSON

