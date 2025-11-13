# Volumio personal radio plugin
Korean Radio Stations(KBS, MBC, SBS) and Linn Radio plugin for Volumio.

- KBS(Korean Broadcasting System): commercial broadcaster in Korea
- MBC(Munhwa Broadcasting Corporation): commercial broadcaster in Korea
- SBS(Seoul Broadcasting System): commercial broadcaster in Korea
- Linn: Highest quality web radio that includes radio, classical, jazz chanel stations

## Change log
### version 1.3.0
* add KBS radio program ablum image and change the album image automatically during playing
* add KBS radio program schedule at setup page
* remove SBC, MBC radio protocol selection at setup page

### version 1.1.4
* fix KBS radio streaming stop playing irregularly

### version 1.1.2
* fix tick sound when you hear SBS,MBC radio station
* add access protocol selection for SBS, MBC station

# How to Add This Plugin to Volumio

1. **Access Your Volumio Device**
   - Use SSH to connect to your Volumio device. If SSH is not enabled, you can enable it by creating an empty file named `ssh` in the boot partition of your Volumio SD card.

2. **Navigate to the Plugins Directory**
   ```bash
   cd /data/plugins/music_service
   ```

3. **Clone the Repository**
   ```bash
   git clone https://github.com/rightway-p/volumio-personal-radio-plugin.git personal_radio
   ```

4. **Install Dependencies**
   ```bash
   cd personal_radio
   npm install --production
   ```

5. **Restart Volumio**
   ```bash
   sudo systemctl restart volumio
   ```

6. **Enable the Plugin**
   - Go to the Volumio web interface.
   - Navigate to `Plugins` > `Installed Plugins`.
   - Find `Personal Radio` and click `Enable`.

# Support
If you like this Volumio plugin please support me and enjoy this radio plugin on Volumio. It's a just a cup of coffee.

<ul>
<li>
  <a href="https://github.com/ChrisPanda/donation" >
    <span>Support in Korea</span>
    <img 
        style="vertical-align: middle; margin-left: 46px"
        src="https://img.shields.io/badge/Support-Buy%20Me%20A%20Coffee-orange.svg?style=for-the-badge"
    />
  </a>
</li>
<li  style="margin-top: 6px">
  <a href="https://paypal.me/ckchrispanda">
    <span>Donation outside Korea</span>
    <img 
        style="vertical-align: middle; margin-left: 5px"
        src="https://img.shields.io/badge/Donate-PayPal-blue.svg?style=for-the-badge" 
    />
  </a>
</li>
</ul>
