## # Following are the Probe/Init sequence:

Enable the PCI device
Request the MMIO/IO resources
Set the DMA mask size for coherent and streaming DMA

## # Following are the Remove/exit sequence:

Release the IRQ resources
Terminate all the DMA operations
Release the DMA resources for both coherent and streaming 
Release the MMIO/IO resources
Disable the device
