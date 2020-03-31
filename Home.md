Основное применение **_операции ИЛИ_** ( **|** ) – установка бита в байте
***
myBits = myByte | 0b00000001; // ставим бит №0
***
myBits **|=** 0b00000001; // идентично предыдущему
***
 установка нужного бита
***
myByte |= (1 << 3); // установка 3-го бита
***
установки нескольких бит сразу
***
myByte |= (1 << 3) | (1 << 4); // ставим бит №3 и 4
***
**TWCR** – _TWI Control Register_
* _bit 7_ – **TWINT**: TWI Interrupt Flag
* _bit 6_ – **TWEA**: TWI Enable Acknowledge Bit
* _bit 5_ – **TWSTA**: TWI _**START**_ Condition Bit
* _bit 4_ – **TWSTO**: TWI _**STOP**_ Condition Bit
* _bit 3_ – **TWWC**: TWI Write Collision Flag
* _bit 2_ – **TWEN**: _**TWI Enable**_ Bit
* _bit 1_ – **Res**: Reserved Bit
* _bit 0_ – **TWIE**: TWI _**Interrupt**_ Enable