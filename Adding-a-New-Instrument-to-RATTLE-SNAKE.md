# 🛠️ Guide for Adding a New Instrument to RATTLE SNAKE

## 🎯 Objective

Allow a new contributor to integrate a new instrument (e.g., a camera, thermometer, spectrometer) into the RATTLESNAKE GUI by:

- Establishing a connection to the hardware,
- Creating a dedicated GUI tab,
- Optionally handling data acquisition and visualization,
- Integrating cleanly into the existing architecture.

## 🧭 Step-by-Step Instructions

### 1. Create a Python Class to Control the Instrument

📁 Location: LIB/MY_INSTRUMENT/myinstrumentctrl.py

This **class** should implement at least:
- A connect() method to open communication,
- A read_data() method (optional),
- A disconnect() method,

- And of course, any specific commands your instrument needs.

Example:

```python
class MyInstrumentCtrl:
    def __init__(self, resource_id=None):
        self.resource_id = resource_id
        self.device = None

    def connect(self):
        import pyvisa
        rm = pyvisa.ResourceManager()
        self.device = rm.open_resource(self.resource_id)
        return self.device.query("*IDN?")

    def read_data(self):
        return float(self.device.query("MEAS:VOLT?"))

    def disconnect(self):
        self.device.close()
```
Of course, you must adapt the library to your specific needs...

### 2. Add a New GUI Tab in Qt Designer

📁 File: UIDIR/rattlesnake_mv_0.10.ui (for the lastest version)

With Qt Designer:
- Add a new tab (QWidget) in the main QTabWidget.
- Place the following elements:
     - A Connect button,
     - A Start/Stop button,
     - A label to display values.

- WARNING: Give them unique object names (e.g., pbConnectMyInstrument, lblMyInstrumentData).

💡 Save the `.ui` file once done.

### 3. Load the Tab in GuiPioneersMainWindow

📁 File: rattlesnake.py

In GuiPioneersMainWindow.__init__():

```python 
from LIB.MY_INSTRUMENT.myinstrumentctrl import MyInstrumentCtrl
...
self.init_myinstrument()

```
Then add the method:

```python 
def init_myinstrument(self):
    self.myinstrument = None
    self.pbConnectMyInstrument.clicked.connect(self.action_connect_myinstrument)
```

### 4. Implement the Connection Logic

In GuiPioneersMainWindow:

```python 
def action_connect_myinstrument(self):
    if self.myinstrument is None:
        self.myinstrument = MyInstrumentCtrl(resource_id="GPIB0::12::INSTR")
        try:
            idn = self.myinstrument.connect()
            self.lblMyInstrumentData.setText(f"Connected: {idn}")
        except Exception as e:
            self.lblMyInstrumentData.setText(f"Error: {e}")
    else:
        self.myinstrument.disconnect()
        self.lblMyInstrumentData.setText("Disconnected")
        self.myinstrument = None
```

### 5. Set Up Live Acquisition (if needed)

If the instrument streams or returns data:

Use a Worker thread:

```python 
from LIB.workers import Worker

def start_reading(self):
    self.worker = Worker(self.read_myinstrument_data)
    self.threadpool.start(self.worker)

def read_myinstrument_data(self):
    while self.myinstrument:
        value = self.myinstrument.read_data()
        QtWidgets.QApplication.instance().postEvent(
            self.lblMyInstrumentData,
            lambda: self.lblMyInstrumentData.setText(f"Value: {value}")
        )
        time.sleep(1)
```