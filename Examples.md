# Basic connection
```
from pyworxcloud import WorxCloud

cloud = WorxCloud("your@email", "password", "worx")

# Initialize connection
auth = cloud.authenticate()

if not auth:
    # If invalid credentials are used, or something happend during
    # authorize, then exit
    exit(0)

# Connect to device with index 0 (devices are enumerated 0, 1, 2 ...)
# and do not verify SSL (False)
cloud.connect(0, False)

# Do your stuff

# Disconnect from the API
cloud.disconnect()
```

# Print out latest state from the API
This can be done in 2 ways

## Option 1:
```
from pyworxcloud import WorxCloud
from pprint import pprint

with WorxCloud("your@email","password","worx", 0, False) as cloud:
    pprint(vars(cloud))
```

## Option 2:
```
from pyworxcloud import WorxCloud
from pprint import pprint

cloud = WorxCloud("your@email", "password", "worx")

# Initialize connection
auth = cloud.authenticate()

if not auth:
    # If invalid credentials are used, or something happend during
    # authorize, then exit
    exit(0)

# Connect to device with index 0 (devices are enumerated 0, 1, 2 ...)
# and do not verify SSL (False)
cloud.connect(0, False)

# Read latest states received from the device
cloud.update()

# Print all vars and attributes of the cloud object
pprint(vars(cloud))

# Disconnect from the API
cloud.disconnect()
```

# Print out states from multiple devices in one account
```
from pyworxcloud import WorxCloud
from pprint import pprint

cloud = WorxCloud("your@email", "password", "worx")

# Initialize connection
auth = cloud.authenticate()

if not auth:
    # If invalid credentials are used, or something happend during
    # authorize, then exit
    exit(0)

for index in cloud.enumerate():
    device = WorxCloud("your@email", "password", "worx")

    # Initialize connection
    device.authenticate()

    # Connect to device with index 0 (devices are enumerated 0, 1, 2 ...)
    # and do not verify SSL (False)
    device.connect(index, False)

    # Read latest states received from the device
    device.update()

    # Print all vars and attributes of the cloud object
    pprint(vars(device))

    # Disconnect from the API for this device
    device.disconnect()

# Disconnect from the API
cloud.disconnect()
```