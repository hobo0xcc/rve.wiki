## リンク集
- https://brennan.io/2020/03/22/sos-block-device/
- http://docs.oasis-open.org/virtio/virtio/v1.0/virtio-v1.0.html

## QEMU Virtio Device Tree
```
	virtio_mmio@10001000 {
		interrupts = <0x01>;
		interrupt-parent = <0x03>;
		reg = <0x00 0x10001000 0x00 0x1000>;
		compatible = "virtio,mmio";
	};
```
