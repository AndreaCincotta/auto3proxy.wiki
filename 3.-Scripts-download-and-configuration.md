## Install service scripts and set up the configuration XML

<h4>Download the scripts</h4>
The scripts called by the auto3proxy service need to be stored inside the folder `/usr/local/bin/auto3proxy`, to set up such folder properly run:

```bash
cd /usr/local/bin
sudo mkdir auto3proxy
cd auto3proxy
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/src/SAMPLE_gateway_conf.xml > SAMPLE_gateway_conf.xml
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/src/base_cfg.cfg > base_cfg.cfg
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/src/end3proxy.sh > end3proxy.sh
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/src/start3proxy.sh > start3proxy.sh
sudo curl -fsSL https://raw.githubusercontent.com/AndreaCincotta/auto3proxy/main/src/stop3proxy.sh > stop3proxy.sh
sudo chmod u+x end3proxy.sh
sudo chmod u+x start3proxy.sh
sudo chmod u+x stop3proxy.sh
```

Now you must set up the configuration XML, the service actually needs a file named `gateway_conf.xml`, so let's make a copy of the reference sample file and rename it:

```bash
sudo cp SAMPLE_gateway_conf.xml gateway_conf.xml
```

The sample file..