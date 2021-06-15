## 2.1 Establishing Functions
|Sl No|Functions|
|-----|---------|
|1|Sense the soap|
|2|Movement of soaps|
|3|Mobile app connectivity|
|4|Movement of robotic arm|
|5|Movement of robot|
|6|Hold the soap tightly and release the soap|
|7|Signal to move the product|
|8|Signal to hold soap|
|9|Signal to raise the robotic arm|
|10|signal to release the soap|
|11|Indication(process completion)|
|12|Movement of wheels/roller/conveyer chain|

## 2.2 Function Tree
![](https://www.linkpicture.com/q/Screenshot-141.png)
## 2.3 Function Cluster
![](https://www.linkpicture.com/q/Screenshot-138.png)

## 2.4 Sub Systems identified
1. Soap handling unit
2. Mobile app unit
3. Robot Handling unit
## 2.5 Establishing Means-Morphological Chart
|Sl No|Suubfunctions|Means 1|Means 2|Means 3|Means 4|
|-----|-------------|-------|-------|-------|-------|
|1|Sense the soap|infrared sensor![](https://tse3.mm.bing.net/th?id=OIP.JCO18-R-gw30Ud7S1tR7ggHaH6&pid=Api&P=0&w=300&h=300)|proximity sensors![](https://tse4.mm.bing.net/th?id=OIP.zDyHHc1KmJghy-YTP-XGUAHaHa&pid=Api&P=0&w=300&h=300)|Ultrasonic sensor![](https://tse2.mm.bing.net/th?id=OIP.nDJ25OmBEbBtSZshiKYx-QHaHa&pid=Api&P=0&w=300&h=300)|Photoelectric sensor![](https://tse4.mm.bing.net/th?id=OIP.eBh6MSBneU9bdb_CHz4CawHaHa&pid=Api&P=0&w=300&h=300)|
|2|Movement of the soaps|Robotic arm![](https://tse1.mm.bing.net/th?id=OIP.4sCCaCetswpzSexFVUKtMQHaHa&pid=Api&P=0&w=300&h=300)|conveyer belt![](https://tse4.mm.bing.net/th?id=OIP.gk26eieb0Df66ufb-X9BMwHaFj&pid=Api&P=0&w=204&h=154)|Pneumatic conveyer![](https://tse1.mm.bing.net/th?id=OIP.TlmBN9TjXCAFUtd_chHurQHaEK&pid=Api&P=0&w=279&h=157)|Chute conveyer![](https://tse2.mm.bing.net/th?id=OIP.c7-hXbA1f1uOTPfF8BOVkwHaHa&pid=Api&P=0&w=300&h=300)|
|3|Mobile app connectivity|Bluetooth![](https://tse4.mm.bing.net/th?id=OIP.a3a937sMvpjeI7K33jQOtAHaHa&pid=Api&P=0&w=300&h=300)|USB-cable![](https://tse1.mm.bing.net/th?id=OIP.lPWWrXMqpGedNdsvUfPSHAHaHa&pid=Api&P=0&w=300&h=300)|Wi-fi![](https://tse1.mm.bing.net/th?id=OIP.GgDg5J-HkLrQrOr3PPGyaAHaE5&pid=Api&P=0&w=253&h=168)|modem and VPN![](https://tse2.explicit.bing.net/th?id=OIP.Lzum9LsX-R9TgO-1qu_m9AHaGE&pid=Api&P=0&w=201&h=166)|
|4|Movement of robotic arm|DC motors and stepper motors![](https://tse2.mm.bing.net/th?id=OIP.PQwxfXffwkeVplweaKqcCwHaHa&pid=Api&P=0&w=300&h=300)|bearings![](https://tse4.mm.bing.net/th?id=OIP._3-Jjd4tbaKH7SFqVXvRxAHaFW&pid=Api&P=0&w=218&h=158)|servo wheels![](https://tse4.mm.bing.net/th?id=OIP.H1MwYiXtvLQ9JZcFGI5SXQHaHa&pid=Api&P=0&w=300&h=300)|Electroactive polymers![](https://tse4.mm.bing.net/th?id=OIP.ktkPbCV10ZYfzfBpstCY5wHaEK&pid=Api&P=0&w=270&h=153)|
|5|Movement of robot|Wheels![](https://tse2.mm.bing.net/th?id=OIP.UWz_p_ZFpSCaIlX_gGNuIgHaEo&pid=Api&P=0&w=291&h=183)|Conveyer chain![](https://tse3.mm.bing.net/th?id=OIP.EfT02rHBswF_tyPfPWvnGwHaFs&pid=Api&P=0&w=226&h=175)|Rollers![](https://tse3.mm.bing.net/th?id=OIP.g8fpSWquHU5b5ZFWTYskMQHaGH&pid=Api&P=0&w=192&h=160)|lathe machines![](https://tse1.mm.bing.net/th?id=OIP.76jL0W4qzM_BEj1gK3yZsgHaJ4&pid=Api&P=0&w=300&h=300)|
|6|Hold the soap tightly and release it|	Gripper![](https://tse2.mm.bing.net/th?id=OIP.ofWLbjjk_G8dD1arVKHAqwHaHa&pid=Api&P=0&w=300&h=300)|Robotic clamp![](https://tse3.mm.bing.net/th?id=OIP.bEcxxUoSGcOqdvhXutyXZAHaHa&pid=Api&P=0&w=300&h=300)|Edge clamp![](https://tse1.mm.bing.net/th?id=OIP.dqaFECoHjZaBJpY49xnA4QHaHa&pid=Api&P=0&w=300&h=300)|Vacuum suction![](https://tse3.mm.bing.net/th?id=OIP.nssWtQjhHRMhE844UMy1wAHaHa&pid=Api&P=0&w=300&h=300)|
|7|Signals to sense,hold,move,release soaps,start machine|Remote control![](https://tse2.mm.bing.net/th?id=OIP.4lU0uQ0VwihX6lfkGGkkXAHaHa&pid=Api&P=0&w=300&h=300)|ATmega16microcontroller![](https://tse2.mm.bing.net/th?id=OIP.F3lEwcsRnAW9PSuV_AX_-gHaHa&pid=Api&P=0&w=300&h=300)|IR transceivers![](https://tse1.mm.bing.net/th?id=OIP.awoEhtPk8UY1H0GWKScRRQHaF7&pid=Api&P=0&w=193&h=155)|transduser![](https://tse2.mm.bing.net/th?id=OIP.n_ExmtaiZI2kRf0ugBBLkwHaF3&pid=Api&P=0&w=196&h=156)|
|8|Movement of wheels|roller![](https://tse1.mm.bing.net/th?id=OIP.sUw3nN2Krtk6QRhthE7PcgHaFj&pid=Api&P=0&w=213&h=160)|conveyer chain![](https://tse4.mm.bing.net/th?id=OIP.LPUe82E1I4gCGGmvNiAIfAHaFj&pid=Api&P=0&w=213&h=161)|DC motor connection![](https://tse1.mm.bing.net/th?id=OIP.9uHDQDs4SsGSw-yKUwqZ-wHaFj&pid=Api&P=0&w=211&h=159)|	
|9|Indication (process completetion)|Buzzer![](https://tse2.mm.bing.net/th?id=OIP.ENQXvL80OGHHrd72FMB6nwHaHa&pid=Api&P=0&w=300&h=300)|LED lights![](https://tse3.mm.bing.net/th?id=OIP.ev_-RBUgufxK19aOaqI4CgHaHa&pid=Api&P=0&w=300&h=300)|Speaker![](https://tse3.mm.bing.net/th?id=OIP.RUxTmDM_mUmBB038LWqzlQHaFj&pid=Api&P=0&w=219&h=165)|LCD screen display![](https://tse1.mm.bing.net/th?id=OIP.0S649dQ-DQS5RC5owEv8UAHaHa&pid=Api&P=0&w=300&h=300)|
## 2.6 Concept Generation
### 2.6.1
## **Concept 1**
![](https://www.linkpicture.com/q/Concept-1.jpeg)
### 2.6.2
## **Concept 2**
![](https://www.linkpicture.com/q/Screenshot-145_3.png)
### 2.6.3
## **Concept 3**
![](https://www.linkpicture.com/q/Concept-3.jpeg)
### 2.6.4
## **Concept 4**
![](https://www.linkpicture.com/q/Concept-4.jpeg)







