# Chilled water storage dispatch

[Open the notebook](CHW_Storage_Dispatch.ipynb) to see the Pyomo model, hourly schedule, and cost comparison.

Electricity gets more expensive at 1 p.m., but the tank starts discharging at 10 a.m. Why? The morning cooling load would push the chiller to 630 kW. Supplying 50 tons of cooling from storage keeps it at 600 kW and avoids a higher monthly demand charge.

The model schedules one chiller and one storage tank over 24 hours. It minimizes energy costs plus any increase in the demand charge above the 570 kW peak already set this month. The tank starts and ends empty, and hourly losses depend on how much cooling is stored.

| Simulated day | Peak demand | Energy cost | Added demand charge |
| --- | ---: | ---: | ---: |
| Without storage | 750 kW | $1,171.68 | $2,520 |
| With storage | 600 kW | $1,116.20 | $420 |

## Run the example

In a Python 3.12 environment with Jupyter, run `python -m pip install -r requirements.txt` and execute the notebook from top to bottom. Pyomo uses the open-source HiGHS solver.

Try setting `demand_rate` to zero. The first discharge moves to 1 p.m., and charging the tank sets a new peak of 780 kW during the lower-priced hours.

The load and rates are synthetic. This example was prepared with AI assistance.
