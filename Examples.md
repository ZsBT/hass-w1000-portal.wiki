## Calculate prices for rezsicsökkentés bullshit and show them on your dashboard

To compose something like this, create a number helper `aramfogyasztas_napi`. This will store the power consumed by yesterday.
![image](https://user-images.githubusercontent.com/4962619/203760464-8e4a0a0f-37fb-4d6d-bd9b-7300581ffd93.png)

### automation.yaml code

This saves the last delta to the helper
```
- alias: villanyóraállás változik
  description: ''
  trigger:
  - platform: state
    entity_id:
    - sensor.w1000_oraallas
  condition:
  - condition: template
    value_template: '{{ (trigger.to_state.state != ''unknown'') and ( trigger.from_state.state
      != trigger.to_state.state )  }}'
  action:
  - service: input_number.set_value
    data:
      value: '{{ trigger.to_state.state|float - trigger.from_state.state|float }}'
    target:
      entity_id: input_number.aramfogyasztas_napi
  mode: single
```


### configuration.yaml code
```
- template:
  - sensor:
    
    - name: tegnapi áramfogyasztás
      unit_of_measurement: "kWh"
      icon: mdi:home-lightning-bolt-outline
      state: >
        {{ states("input_number.aramfogyasztas_napi") |int }}
      
    - name: áramfogyasztás napi Ft
      unit_of_measurement: "Ft"
      icon: mdi:cash
      state_class: measurement
# here comes the magic calculus
      state: >
        {% set kwh = states('input_number.aramfogyasztas_napi')|int %}
        {% set napilimit = 2523 / 365 %}
        {% set rezsiforint = 36 %}
        {% set piaciforint = 70.1 %}
        {% if kwh > napilimit %}
          {{ ( napilimit * rezsiforint + (kwh - napilimit) * piaciforint ) | int }}
        {% else %}
          {{ ( kwh * rezsiforint ) | int }}
        {% endif %}

    - name: áramfogyasztás 31napi Ft
      unit_of_measurement: "Ft"
      icon: mdi:cash-multiple
      state_class: measurement
      state: >
        {{ (states('sensor.aramfogyasztas_napi_ft') | int * 31 / 1000) | round(0)  }}000
```


### Dashboard code
```
type: vertical-stack
cards:
  - type: entities
    title: Rezsidémon
    entities:
      - entity: sensor.w1000_oraallas
        secondary_info: last-changed
      - entity: sensor.tegnapi_aramfogyasztas
        name: tegnapi áramfogyasztás
        secondary_info: last-updated
      - entity: sensor.aramfogyasztas_napi_ft
        name: tegnapi áramköltség
      - entity: sensor.aramfogyasztas_31napi_ft
        name: havi számlára előrevetítve
    state_color: true
    show_header_toggle: false
    header:
      type: picture
      image: >-
        https://api.hvg.hu/Img/981ba3b7-9144-4244-a8b1-39094b1840d5/3467c47b-ff24-4577-9dda-9f5714fd4ac9.jpg
      tap_action:
        action: none
      hold_action:
        action: none
  - type: history-graph
    entities:
      - entity: sensor.aramfogyasztas_31napi_ft
        name: havi számlára vetítve
    hours_to_show: 300
```