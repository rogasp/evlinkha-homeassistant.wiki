### Installation and Configuration Guide

Follow these steps to install and configure the **EVLinkHA** component in Home Assistant:

1. **Download the integration**
   [Latest version](https://github.com/rogasp/evlinkha-homeassistant/releases/latest)  
   Copy the `evlinkha` folder from this repository into the `config/custom_components/` directory of your Home Assistant installation.

2. **Restart Home Assistant**  
   After copying the files, restart Home Assistant so it can detect the new integration.

3. **Add the integration**  
   - Navigate to **Settings → Devices & Services → Add Integration**.
   - Search for `EVLinkHA` and select it.

4. **Enter the required information**  
   You’ll be prompted to provide:
   - **API Key** – your EVLinkHA authorization token.
   - **Environment** – currently only “Production” is available.
   - **Vehicle ID** – the ID of the vehicle used by the integration.

5. **Usage**  
   - The sensors provided by the integration will appear in Home Assistant and update automatically.
   - Use the service `evlinkha.set_charging` to start or stop charging. Specify the `action` parameter with `START` or `STOP`.

After completing these steps, the EVLinkHA component should be installed and ready for use in Home Assistant.
