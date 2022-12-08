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
    - sensor.w1000_import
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
      - entity: sensor.w1000_import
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

## Import/Export overall brief

Thanks to @wrobi for sharing this:

![image](https://user-images.githubusercontent.com/4962619/206485531-3083b83e-5402-4cc3-a05e-b80a11c0e442.png)

```
template:
    - sensor:
        - unique_id: solar_average_daily_production
          attributes:
            friendly_name: Napi átlag termelés
          state: >
            {{ (states('sensor.solaredge_lifetime_energy') | float  / 1000 /
            states('sensor.solar_days_since_installation') | int ) | float(1) | round(2) }}
          unit_of_measurement: 'kWh'
        - unique_id: energy_average_daily_consumption
          attributes:
            friendly_name: Napi átlag fogyasztás
          state: >
            {{ ( (states('sensor.w1000_import') | float - 
            states('sensor.w1000_export') | float  + 
            states('sensor.solaredge_lifetime_energy') | float  / 1000 ) /
            states('sensor.solar_days_since_installation') | int ) | float(1) | round(2) }}
          unit_of_measurement: 'kWh'
        - unique_id: return_of_investment
          attributes:
            friendly_name: Várható megtérülés
          state: >
            {% set return = 0 %}
            {% if (states('sensor.template_energy_average_daily_consumption') != 'unknown' and states('sensor.template_solar_average_daily_production') != 'unknown') %}
                {% set yearly_cons = states('sensor.template_energy_average_daily_consumption') | float  * 365 %}
                {% set yearly_prod = states('sensor.template_solar_average_daily_production') | float  * 365 %}
                {% set discount_price = 36  %}
                {% set market_price = 70.1  %}
                {% set yearly_limit = 2523 %}
                {% set solar_cost = 1340000 %}
                {% if (yearly_cons < yearly_limit) %}
                   {% set costs_wo_solar = ( yearly_cons * discount_price ) %}
                {% else %}
                   {% set costs_wo_solar = ( yearly_limit * discount_price + ( yearly_cons - yearly_limit ) * market_price ) %}
                {% endif %}
                {% if (yearly_cons - yearly_prod < yearly_limit) %}
                   {% set costs_with_solar = ( yearly_cons - yearly_prod ) * discount_price %}
                {% else %}
                   {% set costs_with_solar = yearly_limit * discount_price + ( yearly_cons - yearly_prod - yearly_limit ) * market_price %}
                {% endif %}
                {% set return = solar_cost / ( costs_wo_solar - costs_with_solar ) %}
            {% endif %}
            {{ return | float(0) | round(1) }}
          unit_of_measurement: 'év'


sensor:
- platform: template
  sensors:
    solar_days_since_installation:
      value_template: "{{ ((as_timestamp(now()) - as_timestamp('2022-10-27 00:00:00')) | int /60/1440) | round(0) }}"
      unit_of_measurement: 'Nap'
      entity_id: input_datetime.solar_installaton,sensor.time
      friendly_name: Telepítés óta eltelt napok
```