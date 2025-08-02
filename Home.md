# Project Description

## Project Objective

The objective of the project was to design and implement a control system for a virtual production line built in the Factory IO environment, using TIA Portal V17, the PLCSIM Advanced simulator, and the PackML library. The project was completed as an engineering thesis in the field of Automation and Robotics.

## Production Line Structure

The virtual production line was divided into four main modules, each programmed as an independent unit in accordance with the PackML standard.

### 1. Sorter & CNC
This module consists of two robotic machining centers and a sorting station that uses a vision sensor and actuators. It produces two types of components: lids and bases, which are then sorted based on type.

### 2. Pick & Place
This part includes a 2-axis manipulator equipped with a vacuum gripper, which assembles the lid and base components. A positioning system ensures proper alignment of parts before the assembly operation.

### 3. Palletizer
Finished products are transferred by a 3-axis manipulator onto a pallet. This module enables stacking of products in layers (up to four). Once palletizing is complete, the pallet is sent to the warehouse.

### 4. Warehouse
An automated warehouse consisting of racks, an elevator, an RFID module, and a turntable for changing the direction of pallet transport. The system supports both storage and direct dispatch of pallets.

## Development Tools and Environments

The following tools were used in the project:

- **TIA Portal V17** – environment for programming PLCs and HMI panels.
- **Factory IO** – 3D simulation tool for virtual production lines.
- **PLCSIM Advanced** – Siemens S7-1500 PLC simulator.
- **PackML (LPMLV2022_SIMATIC_V1_0)** – industrial library for standardized machine state control.
- **HMI** – operator interface designed according to PackML standards.

## PackML Implementation

The control of individual modules was based on the LPMLV2022 library provided by Siemens. Each module implemented the `UnitModeStateManager` function block, which manages transitions between machine states (e.g. Idle, Starting, Execute, Completing, Complete, Aborting, etc.).

In addition, the `PackTagsGlueCode` function was used to map process variables to standardized PackML variables (known as PackTags).

All state transitions were implemented according to the OMAC state model, and the logic for each state was defined and programmed individually.

## Operator Panel (HMI)

An HMI panel was developed to provide:

- Monitoring of each module’s current state
- Control command dispatch (Start, Stop, Reset, Hold, etc.)
- Error signaling and alarm messaging
- Manual control of devices (conveyors, actuators, manipulators)

The HMI was designed in accordance with the PackML specification, including standard signal light behavior and warning sound functionality.


============================================================================================================


# Opis projektu

## Cel projektu

Celem projektu było opracowanie i implementacja systemu sterowania wirtualną linią produkcyjną, zbudowaną w środowisku Factory IO, z wykorzystaniem środowiska TIA Portal V17, symulatora PLCSIM Advanced oraz biblioteki PackML. Projekt został zrealizowany jako praca inżynierska na kierunku Automatyka i Robotyka.

## Struktura linii produkcyjnej

Wirtualna linia produkcyjna została podzielona na cztery główne moduły, z których każdy został zaprogramowany jako odrębna jednostka zgodna ze standardem PackML:

### 1. Sorter & CNC
Moduł składa się z dwóch zrobotyzowanych centrów obróbczych oraz sortera wykorzystującego czujnik wizyjny i siłowniki. W module produkowane są dwa typy komponentów: pokrywy (Lid) i bazy (Base), które są następnie sortowane w zależności od typu.

### 2. Pick & Place
Część ta obejmuje 2-osiowy manipulator wyposażony w chwytak podciśnieniowy, który realizuje montaż komponentów typu Lid i Base. System pozycjonujący zapewnia odpowiednie ustawienie elementów przed operacją składania.

### 3. Palletizer
Gotowe produkty są przenoszone przez manipulator 3-osiowy na paletę. Moduł umożliwia układanie produktów warstwowo (do czterech warstw). Po zakończeniu paletyzacji, paleta jest kierowana do magazynu.

### 4. Warehouse
Zautomatyzowany magazyn złożony z regałów, windy, modułu RFID oraz karuzeli do zmiany kierunku transportu palet. System umożliwia zarówno składowanie, jak i bezpośredni odbiór palet bez magazynowania.

## Środowiska i narzędzia

Do realizacji projektu wykorzystano następujące narzędzia:

- **TIA Portal V17** – środowisko do programowania sterowników PLC oraz paneli HMI.
- **Factory IO** – symulator 3D wirtualnych linii produkcyjnych.
- **PLCSIM Advanced** – symulator sterownika S7-1500 do testowania programów PLC.
- **PackML (LPMLV2022_SIMATIC_V1_0)** – biblioteka standardu przemysłowego do zarządzania stanami maszyn.
- **HMI** – interfejs operatorski zaprojektowany zgodnie ze standardem PackML.

## Implementacja PackML

Sterowanie poszczególnymi modułami zostało oparte o bibliotekę LPMLV2022 dostarczoną przez firmę Siemens. W każdym module zaimplementowano funkcję `UnitModeStateManager`, odpowiedzialną za zarządzanie przejściami pomiędzy stanami maszyny (np. Idle, Starting, Execute, Completing, Complete, Aborting, itd.).

Dodatkowo, funkcja `PackTagsGlueCode` została wykorzystana do mapowania zmiennych procesowych do zmiennych standaryzowanych zgodnie z wymaganiami PackML (tzw. PackTags). 

Wszystkie przejścia pomiędzy stanami zostały zrealizowane zgodnie z diagramem OMAC, a logika każdego stanu została opisana i zaimplementowana osobno.

