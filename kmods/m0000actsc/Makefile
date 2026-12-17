#!/bin/make -f
# SPDX-License-Identifier: GPL-2.0+
# Copyright (c) Meta Platforms, Inc. and affiliates.

obj-m += m0000actsc_scmcpld.o
m0000actsc_scmcpld-objs := m0000actsc/m0000actsc_scmcpld_i2c.o fboss_iob_led_trigger.o lib/fbcpld-cdev.o

# DS250DF810 driver
obj-m += ds250df810.o
ds250df810-objs := m0000actsc/ds250df810.o

