
## GPS 

Reference:
1. https://gpsd.gitlab.io/gpsd/NMEA.html#:~:text=An%20NMEA%20sentence%20consists%20of,formatted%20like%20NMEA%2C%20use%20'!'

```
{
  "msgtype": "gps",
  "data": {
    "lastUpdatedTime": 16496969383936,
    "timeToFirstFix": 0,
    "gnrmc": {
      "data_valid": 0,
      "date": 16,
      "heading": 0,
      "hour": 8,
      "lat": 0,
      "lat_lng_dir": 0,
      "lng": 0,
      "min": 28,
      "month": 10,
      "msec": 0,
      "pos_mode": 78,
      "sec": 33,
      "speed_knots": 0,
      "year": 24,
      "latitude": 0,
      "longitude": 0,
      "size": 23
    },
    "gnvtg": {
      "heading": 0,
      "pos_mode": 78,
      "speed_kmph": 0,
      "speed_knots": 0,
      "size": 7
    },
    "gngga": {
      "alt": 0,
      "gps_quality": 0,
      "hdop": 9999,
      "hour": 8,
      "lat": 0,
      "lat_lng_dir": 0,
      "lng": 0,
      "min": 28,
      "msec": 0,
      "nsat_in_use": 0,
      "sec": 33,
      "undulation": 0,
      "latitude": 0,
      "longitude": 0,
      "size": 24
    },
    "gpgsa": {
      "hdop": 9999,
      "mode123": 1,
      "modeMA": 65,
      "nprn": 0,
      "pdop": 9999,
      "prn": [0,0,0,0,0,0,0,0,0,0,0,0],
      "vdop": 9999,
      "size": 9
    },
    "gpgsv": {
      "nsatelliteprn": 5,
      "nsatellites": 5,
      "prn": [
        {
          "azimuth": 261,
          "elev": 24,
          "prn": 37,
          "snr": 0
        },
        {
          "azimuth": 260,
          "elev": 28,
          "prn": 39,
          "snr": 0
        },
        {
          "azimuth": 96,
          "elev": 18,
          "prn": 42,
          "snr": 0
        },
        {
          "azimuth": 242,
          "elev": 59,
          "prn": 40,
          "snr": 0
        },
        {
          "azimuth": 157,
          "elev": 73,
          "prn": 41,
          "snr": 0
        }
      ],
      "size": 27
    },
    "pqgsa": {
      "hdop": 9999,
      "mode123": 1,
      "modeMA": 65,
      "nprn": 0,
      "pdop": 9999,
      "prn": [0,0,0,0,0,0,0,0,0,0,0,0],
      "vdop": 9999,
      "size": 9
    },
    "pqgsv": {
      "nsatelliteprn": 0,
      "nsatellites": 0,
      "prn": [
        
      ],
      "size": 2
    }
  },
  "err": "null",
  "msg": "data received successfully"
}

```

## GSM 4G
Reference:
1. https://auroraevernet.ru/upload/iblock/ff8/kzp3z8yl1ehg49va2owbe23qswlpu5kl.pdf

```
{
  "msgtype": "gsm",
  "data": [
    {
      "type": "ServingCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E2701",
        "PCI": "40",
        "RX_lev": "30",
        "RX_dbm": "-61",
        "EARFCN": "39125",
        "RSRP": "-93",
        "RSSI": "-61",
        "SINR": "5.5"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E2729",
        "PCI": "40",
        "RX_lev": "36",
        "RX_dbm": "-",
        "EARFCN": "3672",
        "RSRP": "-87",
        "RSSI": "-60",
        "SINR": "-6.0"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E272A",
        "PCI": "41",
        "RX_lev": "35",
        "RX_dbm": "-",
        "EARFCN": "3672",
        "RSRP": "-88",
        "RSSI": "-61",
        "SINR": "-2.5"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E270B",
        "PCI": "40",
        "RX_lev": "34",
        "RX_dbm": "-",
        "EARFCN": "1301",
        "RSRP": "-89",
        "RSSI": "-58",
        "SINR": "-0.5"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E270C",
        "PCI": "41",
        "RX_lev": "33",
        "RX_dbm": "-",
        "EARFCN": "1301",
        "RSRP": "-90",
        "RSSI": "-58",
        "SINR": "6.0"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E271F",
        "PCI": "40",
        "RX_lev": "30",
        "RX_dbm": "-",
        "EARFCN": "240",
        "RSRP": "-93",
        "RSSI": "-69",
        "SINR": "1.5"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E2715",
        "PCI": "40",
        "RX_lev": "30",
        "RX_dbm": "-",
        "EARFCN": "39275",
        "RSRP": "-93",
        "RSSI": "-62",
        "SINR": "-2.5"
      }
    },
    {
      "type": "NibCell",
      "tech": "LTE",
      "value": {
        "MCC": "404",
        "MNC": "45",
        "TAC": "21F9",
        "cellID": "C4E2720",
        "PCI": "41",
        "RX_lev": "25",
        "RX_dbm": "-",
        "EARFCN": "240",
        "RSRP": "-98",
        "RSSI": "-68",
        "SINR": "7.5"
      }
    }
  ],
  "err": "null",
  "msg": "data received successfully"
}

```

## GSM 2G

Reference:
1. https://auroraevernet.ru/upload/iblock/ff8/kzp3z8yl1ehg49va2owbe23qswlpu5kl.pdf

```
{
  "msgtype": "gsm",
  "data": {
    "qeng_0": {
      "bcch": 80,
      "bsic": 12,
      "c1_value": 129,
      "c2_value": 129,
      "cellid": 7451,
      "dbM": -67,
      "hsn": 0,
      "lac": 25077,
      "maio": 0,
      "mcc": 404,
      "mnc": 45,
      "rla": 10,
      "rxq_full": 0,
      "rxq_sub": 0,
      "ta": 0,
      "tch": 0,
      "ts": 0,
      "txp": 5,
      "size": 36
    },
    "qeng_1": [
      {
        "bcch": 75,
        "bsic": 63,
        "c1_value": 129,
        "c2_value": 105,
        "cellid": 12142,
        "dbm": -67,
        "lac": 25077,
        "mcc": 404,
        "mnc": 45,
        "ncell": 1,
        "size": 20
      },
      {
        "bcch": 77,
        "bsic": 6,
        "c1_value": 119,
        "c2_value": 95,
        "cellid": 7453,
        "dbm": -70,
        "lac": 25077,
        "mcc": 404,
        "mnc": 45,
        "ncell": 2,
        "size": 20
      },
      {
        "bcch": 74,
        "bsic": 29,
        "c1_value": 99,
        "c2_value": 75,
        "cellid": 7452,
        "dbm": -75,
        "lac": 25077,
        "mcc": 404,
        "mnc": 45,
        "ncell": 3,
        "size": 20
      },
      {
        "bcch": 79,
        "bsic": 32,
        "c1_value": 96,
        "c2_value": 72,
        "cellid": 9983,
        "dbm": -76,
        "lac": 25077,
        "mcc": 404,
        "mnc": 45,
        "ncell": 4,
        "size": 20
      },
      {
        "bcch": 82,
        "bsic": 21,
        "c1_value": 83,
        "c2_value": 59,
        "cellid": 18893,
        "dbm": -79,
        "lac": 25077,
        "mcc": 404,
        "mnc": 45,
        "ncell": 5,
        "size": 20
      },
      {
        "bcch": 0,
        "bsic": 0,
        "c1_value": 0,
        "c2_value": 0,
        "cellid": 0,
        "dbm": 0,
        "lac": 0,
        "mcc": 0,
        "mnc": 0,
        "ncell": 6,
        "size": 20
      }
    ],
    "qeng_2": {
      "arfcn": [
        80,
        84,
        87,
        0,
        0,
        0
      ],
      "size": 12
    },
    "qeng_4": {
      "ba_list": [
        
      ],
      "nrecords": 0,
      "size": 2
    }
  },
  "err": "null",
  "msg": "data received successfully"
}

```



## Acc

```
{
  "msgtype": "acc",
  "data": {
    "scale": 20,
    "freq": 1000,
    "nrecords": 1,
    "accrcds": [
      {
        "ax": -16.384,
        "ay": -16.137,
        "az": -32.542,
        "roll": -23.889207142320387,
        "pitch": -24.278227839904506
      }
    ],
    "starttime": 0,
    "endtime": 0
  },
  "err": "null",
  "msg": "data received successfully"
}

```
## Device info

All the fields are self explanatory

```
{
  "msgtype": "device_info",
  "data": {
    "Device ID": "42BCB15EB912E041",
    "Board Name": "LAFMV2-4G_EC200UCN-P22V9-F1V7-MAY_13_2024_20-DNS-AIOT",
    "IMEI": "867950074545433",
    "Sim NO": "89914509006733862998",
    "Main Firmware ID": "00000000000000000000000000000000000000000000000000000000000000000000",
    "Main Set ID": "c0949a5eac9373902c95e9188a4510fcfcfff7817f21b951a34bb5974b37a2a80100",
    "Main Boot Firmware ID": "00000000000000000000000000000000000000000000000000000000000000000000",
    "Coprocessor Set ID": "c2199dffe61e8a90ce54106049e620c21af40d59ef2519587e4063e016cb4ebb0100",
    "Coprocessor Boot Firmware ID": "8450a228dd92d8562a778b61ddda1cc0ace3271d1743ac678fb816c958a282a80100",
    "Device PublicKey": "7ccb912d5bebf31c0559976c24268dda2c334a08c22ec60b6a3cc40ad2bbfa05"
  },
  "err": "null",
  "msg": "data received successfully"
}

```

## Can

```
{
  "msgtype": "can",
  "data": {
    "upTime": 3646266846,
    "configId": "63621a8fc8f7c854858a1c87924ea70cc197f2ccee7809cde8ab9c58220e7e46",
    "battery_voltage": 47.6,
    "current": 0,
    "soc": 8,
    "maximum_monomer_voltage": 3.407,
    "maximum_unit_voltage_cell_no": 7,
    "minimum_monomer_voltage": 3.404,
    "minimum_unit_voltage_cell_no": 11,
    "maximum_monomer_temperature": 25,
    "maximum_monomer_temperature_cell_no": 1,
    "minimum_monomer_temperature": 24,
    "minimum_monomer_temperature_cell_no": 2,
    "allow_charging": 1,
    "allow_discharging": 1,
    "battery_charging_status": 0,
    "bms_life": 0,
    "residual_capacity": 2.455,
    "charger_status": 0,
    "charge_discharge_cycles": 0,
    "IO_status": 0,
    "load_status": 0,
    "no_of_cells": 14,
    "no_of_temperature_sensors": 4,
    "cell_voltage_01": 3.407,
    "cell_voltage_02": 3.406,
    "cell_voltage_03": 3.404,
    "cell_voltage_04": 3.406,
    "cell_voltage_05": 3.406,
    "cell_voltage_06": 3.406,
    "cell_voltage_07": 3.407,
    "cell_voltage_08": 3.407,
    "cell_voltage_09": 3.407,
    "cell_voltage_10": 3.407,
    "cell_voltage_11": 3.404,
    "cell_voltage_12": 3.406,
    "cell_voltage_13": 3.406,
    "cell_voltage_14": 3.407,
    "cell_voltage_15": 0,
    "battery_temp": 25,
    "cell_temperature_01": 25,
    "cell_temperature_02": 24,
    "cell_temperature_03": 25,
    "cell_temperature_04": 25,
    "cell_temperature_05": -40,
    "cell_temperature_06": -40,
    "cell_temperature_07": -40,
    "monomer_10_equilibrium_state": 0,
    "monomer_11_equilibrium_state": 0,
    "monomer_12_equilibrium_state": 0,
    "monomer_13_equilibrium_state": 0,
    "monomer_15_equilibrium_state": 0,
    "monomer_16_equilibrium_state": 0,
    "monomer_17_equilibrium_state": 0,
    "monomer_18_equilibrium_state": 0,
    "monomer_19_equilibrium_state": 0,
    "monomer_1_equilibrium_state": 0,
    "monomer_20_equilibrium_state": 0,
    "monomer_21_equilibrium_state": 0,
    "monomer_22_equilibrium_state": 0,
    "monomer_23_equilibrium_state": 0,
    "monomer_24_equilibrium_state": 1,
    "monomer_25_equilibrium_state": 1,
    "monomer_26_equilibrium_state": 0,
    "monomer_27_equilibrium_state": 0,
    "monomer_28_equilibrium_state": 0,
    "monomer_29_equilibrium_state": 0,
    "monomer_2_equilibrium_state": 0,
    "monomer_30_equilibrium_state": 0,
    "monomer_31_equilibrium_state": 0,
    "monomer_32_equilibrium_state": 0,
    "monomer_33_equilibrium_state": 0,
    "monomer_34_equilibrium_state": 0,
    "monomer_35_equilibrium_state": 0,
    "monomer_36_equilibrium_state": 0,
    "monomer_37_equilibrium_state": 0,
    "monomer_38_equilibrium_state": 0,
    "monomer_39_equilibrium_state": 0,
    "monomer_3_equilibrium_state": 0,
    "monomer_40_equilibrium_state": 0,
    "monomer_41_equilibrium_state": 0,
    "monomer_42_equilibrium_state": 0,
    "monomer_43_equilibrium_state": 0,
    "monomer_44_equilibrium_state": 0,
    "monomer_45_equilibrium_state": 0,
    "monomer_46_equilibrium_state": 0,
    "monomer_47_equilibrium_state": 0,
    "monomer_48_equilibrium_state": 0,
    "monomer_4_equilibrium_state": 0,
    "monomer_5_equilibrium_state": 0,
    "monomer_6_equilibrium_state": 0,
    "monomer_7_equilibrium_state": 0,
    "monomer_8_equilibrium_state": 0,
    "monomer_9_equilibrium_state": 0,
    "afe_acquisition_chip_malfunction": 0,
    "alarm_cell_over_voltage_level_1": 0,
    "alarm_cell_over_voltage_level_2": 0,
    "alarm_cell_under_voltage_level_1": 0,
    "alarm_cell_under_voltage_level_2": 0,
    "alarm_charge_over_current_level_1": 0,
    "alarm_charge_over_current_level_2": 0,
    "alarm_charging_mos_over_temperature": 0,
    "alarm_charging_temp_high_level_1": 0,
    "alarm_charging_temp_high_level_2": 0,
    "alarm_charging_temp_low_level_1": 0,
    "alarm_charging_temp_low_level_2": 0,
    "alarm_discharge_over_current_level_1": 0,
    "alarm_discharge_over_current_level_2": 0,
    "alarm_discharging_mos_over_temperature": 0,
    "alarm_discharging_temp_high_level_1": 0,
    "alarm_discharging_temp_high_level_2": 0,
    "alarm_discharging_temp_low_level_1": 0,
    "alarm_discharging_temp_low_level_2": 0,
    "alarm_excessive_differential_pressure_level_1": 0,
    "alarm_excessive_differential_pressure_level_2": 0,
    "alarm_excessive_differential_voltage_level_1": 0,
    "alarm_excessive_differential_voltage_level_2": 0,
    "alarm_excessive_temperature_difference_level_1": 0,
    "alarm_excessive_temperature_difference_level_2": 0,
    "alarm_soc_high_level_1": 0,
    "alarm_soc_high_level_2": 0,
    "alarm_soc_low_level_1": 1,
    "alarm_soc_low_level_2": 1,
    "alarm_total_voltage_high_level_1": 0,
    "alarm_total_voltage_high_level_2": 0,
    "alarm_total_voltage_low_level_1": 0,
    "alarm_total_voltage_low_level_2": 0,
    "battery_error_info": 12582912,
    "failure_charging_mos_adhesion": 0,
    "failure_charging_mos_breaker": 0,
    "failure_charging_mos_temp_detection_sensor": 0,
    "failure_current_module": 0,
    "failure_discharging_mos_adhesion": 0,
    "failure_discharging_mos_breaker": 0,
    "failure_discharging_mos_temp_detection_sensor": 0,
    "failure_eeprom_storage": 0,
    "failure_main_pressure_detection_module": 0,
    "failure_main_voltage_detection_module": 0,
    "failure_precharge": 0,
    "failure_short_circuit_protection": 0,
    "intranet_communication_module_malfunction": 0,
    "low_voltage_no_charging": 0,
    "monomer_collect_drop_off": 0,
    "mos_gps_or_soft_switch_mos_of": 0,
    "mos_gps_or_soft_switch_mos_off": 0,
    "rtc_clock_malfunction": 0,
    "single_temp_sensor_fault": 0,
    "vehicle_communication_malfunction": 0
  },
  "err": "null",
  "msg": "data recived successfully"
}

```
## Device IO Data



```
{
  "msgtype": "device_io",
  "data": {
    "di_enabled": 1,
    "di": 1,
    "do_enabled": 6,
    "do": 0,
    "ai_enabled": 23,
    "cnt_enabled": 0,
    "ai": [
      118572,
      0,
      117608,
      41024
    ],
    "counter": [
      
    ],
    "parsedData": {
      "digital_input_0": "1",
      "digital_output_0": "0",
      "digital_output_1": "0",
      "analog_input_0": "118572.0",
      "analog_input_1": "0.0",
      "input_voltage": "11.761",
      "internal_battery": "4.102"
    }
  },
  "err": "null",
  "msg": "data received successfully"
}

```




## Mosfet Control
* > **When Command Received by Device**  
```kotlin

{
  "msgtype": "mosfet_control_cmd",
  "data": {
    "cmd_type": "allowchg",
    "status": "CMD_RECEIVED",
    "message": "Command Received by Device"
  },
  "err": null,
  "msg": "Received data successfully"
}

```

* > **When Command Executed by Device is Success**  
```kotlin

{
  "msgtype": "mosfet_control_cmd",
  "data": {
    "cmd_type": "allowchg",
    "status": "CMD_SUCCESS",
    "message": "Command Executed by Device is Success"
  },
  "err": null,
  "msg": "Received data successfully"
}

```

* > **When Comand Executed by device is Failed**  
```kotlin

{
  "msgtype": "mosfet_control_cmd",
  "data": {
    "cmd_type": "allowchg",
    "status": "CMD_FAILED",
    "message": "Command Executed by Device is Failed"
  },
  "err": null,
  "msg": "Received data successfully"
}


```





## Error Body (General)

```
if any error occurred

{
  "msgtype": "MsgType",
  "data": null,
  "err": {
    "key": "some key",
    "info": "some info"
  },
  "msg": "some message"
}

```



