# 1. Activation and Deactivation of the Alert Mode
Whenever the sensor operates in periodic data acquisition mode the alert mode is active. It is possible to deactivate the limit for temperature and humidity individually, by setting the Minimum setpoint to values higher than the Maximum set point (LowSet>HighSet for deactivation of the alert mode).
# 2. Alert Mode Limits
The limits can be controlled by the user through the corresponding commands (see Table 2). SHT3x-DIS allows to set different limits for temperature and humidity as well as for high and low limits. Additionally, the activation and the deactivation of the alert can be controlled separately from another, by choosing the set and clear limit appropriately. This allows to remove fast oscillations of the ALERT pin close to set limit values. The different limits are shown in Figure 1.
![Figure 1](https://image.ibb.co/b210MR/alertsht31fig1.png)
## Standard values for the Alert Limits
* high alert limit
   * set limit - 80% / 60°C 
   * clear limit - 79% / 58°C
* low alert limit
   * Clear limit - 22% / -9°C 
   * set limit - 20% / -10°C
# 3. Further condition that can raise an alert
The ALERT pin will also become active (high) after powerup and after resets, regardless whether the later was triggered by a brown-out, by a user command (soft reset, general call) or via the nRESET pin.

In addition to the alert pin being high you can see the cause of the alert by calling readStatusRegister() which will return a container of type SHT31D_CC::SHT31D_RegisterStatus see the documentation for the relevant members. 
