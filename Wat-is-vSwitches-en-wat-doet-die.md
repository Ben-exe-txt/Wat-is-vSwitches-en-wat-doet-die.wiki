Een vSwitch (virtuele switch) is een softwarematige switch die binnen een hypervisor (zoals VMware ESXi) draait en virtuele machines (VM's) met elkaar en met het fysieke netwerk verbindt. Het functioneert op dezelfde manier als een fysieke switch, maar werkt volledig in de softwareomgeving van een hypervisor.

Wat doet een vSwitch?
Verbindt virtuele machines:

vSwitches maken communicatie tussen VM's mogelijk die zich op dezelfde host bevinden. VM's die aan dezelfde virtuele switch zijn gekoppeld, kunnen gegevens met elkaar uitwisselen alsof ze op een fysiek netwerk zijn aangesloten.
Verbindt VM's met het fysieke netwerk:

Via een physical NIC (pNIC), die ook wel een "uplink" wordt genoemd, verbindt de vSwitch virtuele machines met het fysieke netwerk buiten de hypervisor. Dit stelt VM's in staat om toegang te krijgen tot resources buiten de host, zoals internet of andere fysieke apparaten op het netwerk.
Verkeersbeheer:

Net als bij fysieke switches kan een vSwitch netwerkverkeer beheren door middel van VLAN’s (Virtual Local Area Networks) en netwerksegmentatie, waardoor het netwerkverkeer wordt georganiseerd en gescheiden op basis van gebruik, beveiliging of prestatievereisten.
Beveiliging:

vSwitches ondersteunen ook beveiligingsinstellingen zoals MAC-adresfiltering, promiscuous mode (om te bepalen welke verkeer op een netwerkinterface wordt bekeken), en kunnen beleid toepassen voor zaken zoals traffic shaping om bandbreedte te beheersen.
Soorten vSwitches:
Standard vSwitch (vSS):

Dit is de basisversie van een virtuele switch die VM's op een enkele ESXi-host verbindt. Configuraties zijn per host afzonderlijk en worden niet centraal beheerd.
Distributed vSwitch (vDS):

Deze geavanceerdere versie wordt beheerd via VMware vCenter en biedt centralisatie van netwerkconfiguraties over meerdere ESXi-hosts. Het maakt consistente netwerkbeheerinstellingen mogelijk in een hele cluster van ESXi-servers.
Voordelen van vSwitches:
Efficiëntie: Vermindert de noodzaak van fysieke netwerkapparatuur en vermindert de complexiteit.
Schaalbaarheid: Gemakkelijk om meer virtuele machines toe te voegen en te beheren binnen hetzelfde netwerk.
Flexibiliteit: Vergemakkelijkt netwerkconfiguraties zonder fysieke wijzigingen in de infrastructuur.
In een virtuele infrastructuur zijn vSwitches essentieel voor het mogelijk maken van netwerken tussen virtuele machines en tussen virtuele en fysieke apparaten.