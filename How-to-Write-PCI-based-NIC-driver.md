## Following are the Probe/Init sequence:

Enable the PCI device

pci_enable_device: The function primarily performs the following operations
wake up the PCI device if it's in suspended state
Allocate MMIO/IO resources if BIOS not
Allocate the IRQ resources if BIOS not

Eventually this function enable the 0th and 1 bit positions command doamin in pic configuration space, it means turn on memory mapping and I/O mapping.

Request the MMIO/IO resources
Set the DMA mask size for coherent and streaming DMA

## Following are the Remove/exit sequence:

Release the IRQ resources
Terminate all the DMA operations
Release the DMA resources for both coherent and streaming 
Release the MMIO/IO resources
Disable the device
