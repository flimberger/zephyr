.. zephyr:board:: kit_psc3m5_2go

Overview
********

TBD

Hardware
********

For more information about the PSC3M5 SoC and KIT_PSC3M5_2GO board:

- `PSOC Control C3 SoC Website`_
- `KIT_PSC3M5_2GO Board Website`_

Kit Features:
=============

TBD

Kit Contents:
=============

- 2GO board
- Screwdriver
- Quick Start Guide

Supported Features
==================

.. zephyr:board-supported-hw::

Build blinking led sample
*************************

Here is an example for building the :zephyr:code-sample:`blinky` sample application.

.. zephyr-app-commands::
   :zephyr-app: samples/basic/blinky
   :board: kit_psc3m5_2go
   :goals: build

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

TBD

.. _PSOC Control C3 SoC Website:
    https://www.infineon.com/cms/en/product/microcontroller/32-bit-psoc-arm-cortex-microcontroller/32-bit-psoc-control-arm-cortex-m33-mcu/

.. _KIT_PSC3M5_2GO Board Website:
   https://www.infineon.com/evaluation-board/KIT-PSC3M5-2GO
