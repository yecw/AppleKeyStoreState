# AppleKeyStoreState

AppleKeyStore state and selector handling.

Used with `sheng-aks=1`.

Key wrapping is software: the device key derives from the identity the board returns through `native_aks_device_id`, and the board must return one. This is not hardware data protection. Reference key operations and device lock stay unsupported.

Sources match [UniXNU/AppleKeyStoreState](https://github.com/UniXNU/AppleKeyStoreState) at `8c70daf814aafdf4a3d35e40dde0322655fd0a83`, the catalog revision pinned by the 16K kebab trees. Those trees do not vendor `NativeKeyStoreEvents.cpp`. The 4K kebab tree was not used.

Runtime source filename remains `NativeKeyStoreEvents.cpp`. Host check: `python3 test_closed_boundary.py`.

Build and interface details: [documentation](https://unixnu.com/drivers/apple-key-store-state). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
