# Wrapper Makefile for out-of-tree mt76 build
# The actual Kbuild definitions are in Kbuild file

KDIR ?= /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

# Config options for mt7927 build
EXTRA_CFLAGS += -DCONFIG_MT76_CORE=m
EXTRA_CFLAGS += -DCONFIG_MT76_USB=m
EXTRA_CFLAGS += -DCONFIG_MT76_SDIO=m
EXTRA_CFLAGS += -DCONFIG_MT76x02_LIB=m
EXTRA_CFLAGS += -DCONFIG_MT76x02_USB=m
EXTRA_CFLAGS += -DCONFIG_MT76_CONNAC_LIB=m
EXTRA_CFLAGS += -DCONFIG_MT792x_LIB=m
EXTRA_CFLAGS += -DCONFIG_MT792x_USB=m
EXTRA_CFLAGS += -DCONFIG_MT7925_COMMON=m
EXTRA_CFLAGS += -DCONFIG_MT7925E=m
EXTRA_CFLAGS += -DCONFIG_PCI=y

all: modules

modules:
	$(MAKE) -C $(KDIR) M=$(PWD) \
		CONFIG_MT76_CORE=m \
		CONFIG_MT76_USB=m \
		CONFIG_MT76_SDIO=m \
		CONFIG_MT76x02_LIB=m \
		CONFIG_MT76x02_USB=m \
		CONFIG_MT76_CONNAC_LIB=m \
		CONFIG_MT792x_LIB=m \
		CONFIG_MT792x_USB=m \
		CONFIG_MT7925_COMMON=m \
		CONFIG_MT7925E=m \
		modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
	rm -f *.o *.ko *.mod.c *.mod *.symvers *.order .*.cmd
	rm -rf .tmp_versions
	find . -name "*.o" -delete
	find . -name "*.ko" -delete
	find . -name ".*.cmd" -delete
	find . -name "*.mod" -delete
	find . -name "*.mod.c" -delete

.PHONY: all modules clean
