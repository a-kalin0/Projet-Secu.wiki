<details>
<summary> VLAN SERVER_INTRA </summary>

### SW-02
```
hostname SW-02
vlan 20 
name SERVEUR_INTRA
int range g0/0-3
switchport mode access
switchport access vlan 20
int vlan 20
ip add 192.168.20.1 255.255.255.0
exit
ip default-gateway 192.168.20.254
int g1/0
switchport trunk encapsulation dot1q
sw mode trunk
```
### AD (Windows Server 2022)

* Nom du serveur : WindowsServer

* Fuseau horaire : (UTC+01:00) Bruxelles, Copenhague, Madrid, Paris

* adresse Ipv4 : 192.168.20.4

* Rôles attribués : 
  - Active Directory Domain Service
  - DHCP
  - DNS

* DHCP : 2 pools créés :
   - 192.168.30.0 (pour les médecins)
   - 192.168.40.0 (pour les secrétariat)

### WEB SERVER

* **Redirection vers le protocole HTTPS** : la redirection permanente vers HTTPS garanti la sécurité des données, renforce la confiance des utilisateurs.

* **Certificat SSL/TLS** : Générer un certificats SSL/TLS pour chiffrer les données transitant entre le serveur et les clients. Pour garantir la confidentialité des informations échangées.

### DB_INTRA
```
config
```
### FILE SERVER
```
config
```

</details>

<details>
<summary> FW-INTRA-02 </summary>

### Routage

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/a6b64d19-5f08-48cc-becf-97eb2dc233fe)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/c8cf4c8c-e79f-4da7-bfa4-e5ac9951ba1f)

### Interfaces

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/6b88e856-245a-4ff5-9ef8-8253e647321f)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/338989e3-6247-4715-a5f3-2247a99fafdb)

### Règles de Parefeu

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/43536458-5599-40bc-b6d5-cfe2d8c96fd5)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/ff64e4b9-9f17-4585-a9ba-30ffb8b13c1a)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/afdc4cfe-2dbc-4438-96b8-2106e05ceae0)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/c042b99e-e18b-418a-b06a-21a345f564e2)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/51cc8460-4bea-4d44-9f05-443623754091)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/f21ad6ce-c667-4671-b8b3-8f884c5c2fca)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/7b7bbfc5-5fcd-40a6-91c6-a7974b17ef64)

![image](https://github.com/a-kalin0/Projet-Secu/assets/114411228/b1d87fb6-d785-4639-bb42-b8281b00021f

</details>
**Config XLM FW-intra-02**

<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>pfSense</hostname>
		<domain>home.arpa</domain>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
			<member>0</member>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<bcrypt-hash>$2b$10$13u6qwCOwODv34GyCMgdWub6oQF3RX0rG7c3d3X4JvzuEmAXLYDd2</bcrypt-hash>
			<uid>0</uid>
			<priv>user-shell-access</priv>
		</user>
		<nextuid>2000</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>http</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>657e1e4608c47</ssl-certref>
			<dashboardcolumns>2</dashboardcolumns>
			<webguicss>pfSense.css</webguicss>
			<logincss>1e3f75;</logincss>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
		<language>fr_FR</language>
		<timezone>Etc/UTC</timezone>
		<dnsallowoverride></dnsallowoverride>
		<dns1host></dns1host>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>em0</if>
			<descr><![CDATA[SWL3]]></descr>
			<spoofmac></spoofmac>
			<ipaddr>192.168.21.254</ipaddr>
			<subnet>24</subnet>
		</wan>
		<lan>
			<enable></enable>
			<if>em1</if>
			<descr><![CDATA[PC]]></descr>
			<spoofmac></spoofmac>
			<ipaddr>192.168.22.2</ipaddr>
			<subnet>24</subnet>
		</lan>
		<opt1>
			<descr><![CDATA[em2]]></descr>
			<if>em2</if>
			<enable></enable>
			<spoofmac></spoofmac>
		</opt1>
		<opt2>
			<descr><![CDATA[VLAN20]]></descr>
			<if>em2.20</if>
			<enable></enable>
			<ipaddr>192.168.20.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt2>
	</interfaces>
	<staticroutes>
		<route>
			<network>192.168.10.0/24</network>
			<gateway>WANGW</gateway>
			<descr><![CDATA[route vers le r&eacute;seau 10.0]]></descr>
		</route>
		<route>
			<network>192.168.31.0/24</network>
			<gateway>WANGW</gateway>
			<descr><![CDATA[route vers le r&eacute;seau interm&eacute;diaire 31]]></descr>
		</route>
		<route>
			<network>192.168.30.0/24</network>
			<gateway>WANGW</gateway>
			<descr><![CDATA[route vers le VLAN 30 MEDECIN (.30.0)]]></descr>
		</route>
		<route>
			<network>192.168.40.0/24</network>
			<gateway>WANGW</gateway>
			<descr><![CDATA[route vers le VLAN 40 SECRETARIAT (.40.0)]]></descr>
		</route>
	</staticroutes>
	<dhcpd>
		<lan>
			<range>
				<from>192.168.1.100</from>
				<to>192.168.1.199</to>
			</range>
		</lan>
	</dhcpd>
	<dhcpdv6>
		<lan>
			<range>
				<from>::1000</from>
				<to>::2000</to>
			</range>
			<ramode>disabled</ramode>
			<rapriority>medium</rapriority>
		</lan>
	</dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
	</syslog>
	<nat>
		<outbound>
			<mode>automatic</mode>
		</outbound>
	</nat>
	<filter>
		<rule>
			<id></id>
			<tracker>1702849595</tracker>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<direction>any</direction>
			<floating>yes</floating>
			<interface>any</interface>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1702849595</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702849595</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702992535</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.20.4</address>
			</source>
			<destination>
				<address>192.168.50.0/24</address>
			</destination>
			<log></log>
			<descr><![CDATA[Interdiction de l&#039;AD &agrave; joindre le vlan 50]]></descr>
			<updated>
				<time>1702992535</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702992535</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702991789</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.20.4</address>
			</source>
			<destination>
				<address>192.168.60.0/24</address>
			</destination>
			<log></log>
			<descr><![CDATA[Interdiction de l&#039;AD &agrave; joindre le vlan 60]]></descr>
			<created>
				<time>1702991789</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702992511</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702992491</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.20.4</address>
			</source>
			<destination>
				<address>192.168.70.0/24</address>
			</destination>
			<log></log>
			<descr><![CDATA[Interdiction de l&#039;AD &agrave; joindre le vlan 70]]></descr>
			<updated>
				<time>1702992491</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702992491</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702940452</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>192.168.40.0/24</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
				<port>67</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation de l&#039;AD &agrave; accepter les requetes DHCP du VLAN40]]></descr>
			<created>
				<time>1702940452</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702972834</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702940640</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>192.168.30.0/24</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
				<port>67</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation de l&#039;AD &agrave; accepter les requetes DHCP du VLAN30]]></descr>
			<created>
				<time>1702940640</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702972847</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702976366</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>192.168.30.0/24</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise l&#039;AD &agrave; accepter les requ&ecirc;tes DNS  du VLAN MEDECIN]]></descr>
			<created>
				<time>1702976366</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702976764</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702976622</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>192.168.40.0/24</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise l&#039;AD &agrave; accepter les requ&ecirc;tes DNS  du VLAN SECRETARIAT]]></descr>
			<created>
				<time>1702976622</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702976808</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702980603</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.40.0/24</address>
			</source>
			<destination>
				<address>192.168.20.5</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise le VLAN SECRETARIAT &agrave; acc&eacute;der au serveur web interne en HTTPS]]></descr>
			<updated>
				<time>1702980603</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702980603</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702980462</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.30.0/24</address>
			</source>
			<destination>
				<address>192.168.20.5</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise le VLAN MEDECIN &agrave; acc&eacute;der au serveur web interne en HTTPS]]></descr>
			<updated>
				<time>1702980462</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702980462</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702983014</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.40.0/24</address>
			</source>
			<destination>
				<address>192.168.20.5</address>
				<port>80</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise le VLAN SECRETARIAT &agrave; acc&eacute;der au serveur web interne en HTTP]]></descr>
			<created>
				<time>1702980603</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702983140</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702983212</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.30.0/24</address>
			</source>
			<destination>
				<address>192.168.20.5</address>
				<port>80</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise le VLAN MEDECIN &agrave; acc&eacute;der au serveur web interne en HTTP]]></descr>
			<updated>
				<time>1702983212</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702983212</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702983369</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.20.5</address>
			</source>
			<destination>
				<address>192.168.20.2</address>
				<port>3306</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorise le serveur web interne &agrave; acc&eacute;der &agrave; la db interne]]></descr>
			<updated>
				<time>1702983369</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702983369</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840389</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echorep</icmptype>
			<source>
				<address>192.168.0.0/16</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
			</destination>
			<descr><![CDATA[traffic ping des VLANS vers l&#039;AD]]></descr>
			<created>
				<time>1702840389</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702975286</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702942415</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1702942415</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702942415</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702849538</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr></descr>
			<created>
				<time>1702849538</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702856052</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840404</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic http]]></descr>
			<updated>
				<time>1702840404</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840404</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840419</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic https]]></descr>
			<updated>
				<time>1702840419</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840419</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840588</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic ping]]></descr>
			<updated>
				<time>1702840389</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840389</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840589</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic http]]></descr>
			<updated>
				<time>1702840404</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840404</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840590</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic https]]></descr>
			<updated>
				<time>1702840419</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840419</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840178</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.20.0/24</address>
			</source>
			<destination>
				<address>192.168.21.0/24</address>
			</destination>
			<descr><![CDATA[traffic ping]]></descr>
			<created>
				<time>1702840178</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702844529</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840157</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic http]]></descr>
			<updated>
				<time>1702840157</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840157</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702840206</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[traffic https]]></descr>
			<updated>
				<time>1702840206</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702840206</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702939756</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>192.168.0.0/16</address>
			</source>
			<destination>
				<address>192.168.20.4</address>
				<port>67</port>
			</destination>
			<log></log>
			<descr><![CDATA[autorisation pour l&#039;AD d&#039;&eacute;couter les requ&ecirc;tes DHCP]]></descr>
			<updated>
				<time>1702939756</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702939756</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702936791</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>echorep</icmptype>
			<source>
				<address>192.168.30.0/24</address>
			</source>
			<destination>
				<address>192.168.20.0/24</address>
			</destination>
			<log></log>
			<descr><![CDATA[autorisation pour pinguer le vlan20  SERVEUR -INTRA]]></descr>
			<updated>
				<time>1702936791</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702936791</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702937364</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.30.0/24</address>
				<port>443</port>
			</source>
			<destination>
				<address>192.168.2.5</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[autorisation du vlan 30 de se connecter au serveur web]]></descr>
			<created>
				<time>1702937364</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702990903</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702990942</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.40.0/24</address>
				<port>443</port>
			</source>
			<destination>
				<address>192.168.2.5</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[autorisation du vlan 40 de se connecter au serveur web]]></descr>
			<updated>
				<time>1702990942</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702990942</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702844968</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.20.4</address>
				<port>443</port>
			</source>
			<destination>
				<address>192.168.10.2</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[autorisation pour l&#039;AD de se connecter &agrave; internet en HTTPS]]></descr>
			<created>
				<time>1702844968</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702938950</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<disabled></disabled>
		</rule>
		<rule>
			<id></id>
			<tracker>1702938401</tracker>
			<type>block</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.20.2</address>
				<port>3306</port>
			</destination>
			<log></log>
			<descr><![CDATA[refus de connexion d&#039;une adresse publique se connecte &agrave; la DB interne]]></descr>
			<created>
				<time>1702938401</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702938506</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702848693</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1702848693</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702848693</time>
				<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<separator>
			<opt1></opt1>
			<lan></lan>
			<opt2>
				<sep0>
					<row>fr1</row>
					<text><![CDATA[Traffic ICMP]]></text>
					<color>bg-info</color>
					<if>opt2</if>
				</sep0>
				<sep1>
					<row>fr2</row>
					<text><![CDATA[Traffic HTTPS/HTTP]]></text>
					<color>bg-info</color>
					<if>opt2</if>
				</sep1>
				<sep2>
					<row>fr5</row>
					<text><![CDATA[Interdiction]]></text>
					<color>bg-danger</color>
					<if>opt2</if>
				</sep2>
			</opt2>
			<wan>
				<sep0>
					<row>fr3</row>
					<text><![CDATA[Traffic DHCP]]></text>
					<color>bg-warning</color>
					<if>wan</if>
				</sep0>
				<sep1>
					<row>fr5</row>
					<text><![CDATA[Traffic DNS]]></text>
					<color>bg-info</color>
					<if>wan</if>
				</sep1>
				<sep2>
					<row>fr7</row>
					<text><![CDATA[Traffic HTTPS]]></text>
					<color>bg-success</color>
					<if>wan</if>
				</sep2>
				<sep3>
					<row>fr11</row>
					<text><![CDATA[DB]]></text>
					<color>bg-info</color>
					<if>wan</if>
				</sep3>
			</wan>
			<floatingrules></floatingrules>
		</separator>
	</filter>
	<shaper></shaper>
	<ipsec>
		<client></client>
	</ipsec>
	<aliases></aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
	</rrd>
	<widgets>
		<sequence>system_information:col1:show,disks:col1:show,netgate_services_and_support:col2:show,interfaces:col2:show</sequence>
		<period>10</period>
	</widgets>
	<openvpn></openvpn>
	<dnshaper></dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
	</unbound>
	<vlans>
		<vlan>
			<if>em2</if>
			<tag>20</tag>
			<pcp></pcp>
			<descr><![CDATA[Vlan 20 : SERVEUR-INTRA]]></descr>
			<vlanif>em2.20</vlanif>
		</vlan>
	</vlans>
	<qinqs></qinqs>
	<revision>
		<time>1702995952</time>
		<description><![CDATA[admin@192.168.22.1 (Local Database): Firewall: Rules - toggle selected firewall rules.]]></description>
		<username><![CDATA[admin@192.168.22.1 (Local Database)]]></username>
	</revision>
	<gateways>
		<gateway_item>
			<interface>wan</interface>
			<gateway>192.168.21.1</gateway>
			<name>WANGW</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Gateway vers le SWL3]]></descr>
			<gw_down_kill_states></gw_down_kill_states>
			<monitor>192.168.21.1</monitor>
		</gateway_item>
		<defaultgw4>WANGW</defaultgw4>
		<defaultgw6>-</defaultgw6>
	</gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>657e1e4608c47</refid>
		<descr><![CDATA[GUI default (657e1e4608c47)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJUGVZN1hib0dNTlV3RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRsTVdVME5qQTRZelEzTUI0WERUSXpNVEl4TmpJeU1ERTBNbG9YCkRUSTFNREV4TnpJeU1ERTBNbG93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRsTVdVMApOakE0WXpRM01JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBMWxyN3NWMjYwL29nCjBneXpJZlhVVlJTUk4yT2JuV1hnTWFHTDRHYTBkT1JkOEZEUHVyN0dSNlY5ZTJaSVZzWDBlbW5FVCtDTk1RcUkKd3dJY1VqeTl4MTcvZnExQ25jY1B3VW9xRDZZT0RYSnFUc3FsQjQ1dWJ4SW1Bc3RZQ1J6bFFPRkF0djhoSG1aWgovRndUYm9OSDFtVHNmNkozaUNpQy8xS0tEZDhzSTU5SkFqZ3l2MEdYWFRTSGtPQzJndEtFWHZha3dOaGpzaGZBClk0aVl5SGNpb2s0ZjRuak1UaTJBYVo3RXZtNmEyclN6Z3hFN2pyTTRNMS9oZW5lNUxYcWpNZWw5ZnhSVzZiSHkKd3JHeDl4ZE1jeWgrM1VNZGtRZFdTMFpCdFFGcnk4T3lCNzdBa1R6ZnY2QitQQytwYXFOQ3JKWHg4YjdETTFXNwphVGdhM0xkS2hRSURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZMdEtQUEZHc3R1VEpLRXZqUE8vRXdRRwpPTHBlTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVTMKWlRGbE5EWXdPR00wTjRJSVBlWTdYYm9HTU5Vd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFOMlV4WlRRMk1EaGpORGN3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFNQUMrelh4TkcrcW14Z0hSZS9ZTFVJTjZWV0kydDYvZWlGL2dDVGMKQXo2akdOOTZ3Y1ExWEdYbFV5ZVluaGV3VnlMUC9wUDNoWThzdFBVQ00yL2p1N1hvTGpCbVdQZ0NZMlRQalhZQgp5YWxXNnEzVXRkM2k0UEN0dlUzdmFXNURQN1ZEaHk1TTN6ejAva3JMVit6bGU0bk1DME1mbS80K3FLdmM3eWxLCjh5OFlaUnFIK0J4TkJWVnBDOVBJOWxVVzBzZUhDallSbnJ5eWFtUmR6cVdnS0FkcVVURkRDTjJhOUErN0tRTHAKU0Jvd2tCZENzQmUzUlVXajcvTy8wb25sVXBxbmtrT0ZtbCszZmtmd24vYWZ1WGlFRXgzb1V1RWJVNWtUUHJOTAo2Wko4cTdHcXhNY0loYlp6ZlFxQzhtTVlWK3pib0NmTUEwQmlkYXVaOWxaNExFWT0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2Z0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktnd2dnU2tBZ0VBQW9JQkFRRFdXdnV4WGJyVCtpRFMKRExNaDlkUlZGSkUzWTV1ZFplQXhvWXZnWnJSMDVGM3dVTSs2dnNaSHBYMTdaa2hXeGZSNmFjUlA0STB4Q29qRApBaHhTUEwzSFh2OStyVUtkeHcvQlNpb1BwZzROY21wT3lxVUhqbTV2RWlZQ3kxZ0pIT1ZBNFVDMi95RWVabG44ClhCTnVnMGZXWk94L29uZUlLSUwvVW9vTjN5d2puMGtDT0RLL1FaZGROSWVRNExhQzBvUmU5cVRBMkdPeUY4QmoKaUpqSWR5S2lUaC9pZU14T0xZQnBuc1MrYnByYXRMT0RFVHVPc3pnelgrRjZkN2t0ZXFNeDZYMS9GRmJwc2ZMQwpzYkgzRjB4ektIN2RReDJSQjFaTFJrRzFBV3ZMdzdJSHZzQ1JQTisvb0g0OEw2bHFvMEtzbGZIeHZzTXpWYnRwCk9CcmN0MHFGQWdNQkFBRUNnZ0VBQTJjVnF4UWMwaDZjcjI0L2d3dCs5UXdnTTFhT2N0VGFLK1RhUStsU3kxbVEKc0M3b04rNVlBVzBtd25NTGlrSnNNTUZGdWlyZ3N1V1lQdGc2dTRkMnBSZmtvR01wdFRnaXVqa1kxU29YKzYzKwo4cTgrMHJ3M3ZwQksydGZWZ1plRzFYSjk3MzhQVEljOWFISE1ab0JlVkpDWGtkTWN2Zm1UL1crVy9NUzMwNmVTCmlyVkJyMitadVFSWlMzdGpkM05GTGsxZWgvVkUrejc3UWZxeHlWUUI2VmZ2Y2VFbDZnS0hpVXVVcmRNbjZwZ28KNXNRVTB4Nk01UTZCS1RGa1p1TlpmYlNWWnBQOHJYN1NNVlZCU2tsbUN5c3NpZnE4a2ZJQ1Q4amwvbTlHQm0xUApHZHJTcWNaUjFTVVJQYWpyK3IzdDB3L2sybWtBa2NldXJVaVZoRnhhWlFLQmdRRHhQRWo0WW0rMTJ1dDRtL2tlCjMwRFl6d1daSEJHL1lnZnlvV2FlUUkrYlJ2MVphdGNIcWM5YkdzVTJBS2YxWUZ0TnRLL2FsRWhOYm5URjVDRXoKYWJzMkMwcGU4Rk4zK29WR3ZHVXl3QnRYVmsxQzVyOE5abTdjLzNHV2w3T3VJSHVBaUwwTE9UZEFMWFRZU1BOWQp1ZDlLSjBLamxKd1VBTXVhMGQvRERabHRjd0tCZ1FEamVZbHJranJWZHA3SG92VWpuUDFnc2xhM0tNMmcvS2JGCkVzWnFGRXpGUi83Tlp5bTcvWlYxMFZLaC85akJiWWpacE14R3JrbkdoMkluamluV0tZVVlaOUFrNm5HblhkNFcKTllSZDNJRlVza0NiWnZ5Qk1XemE5T29ocEFGRE1vcUE4Q05MRG5Na0xGSHc1L1ZKelJZdk85RjdQUmxycVpQdwpuVzdJNzJKcUp3S0JnUURZTEJXWHYxNHJzSW5pQXFNekx3eUZQTDdmZlcvSitLYjJuZnUvUkV0cjhpbUZ2MkFCCjFnR2l1bEtQR2Zkb3czZ09JaVNUMHQwWHhpdU9TZWdXa21EWkJUVVg3blJkeDNrMjhnd2RkbGtKNHFSSmwwME4KVFFWN3RNeXREalJOalg0ZXFHbi9iTDQrSEgzZ2N6N2QrM0pFbVBuMmJHMlEzMFdVN3cxOVZPcHdVUUtCZ1FDZwpFYlVleWo2MldZdHZ4ZjhrZVdOZk9QK0dVYU1wUnNCLzZ5OU9GRXpWZ2swTjh5dE9DeXF5Um9NVVZqb01HdXp5CjRtR1Exekk1RHFtR1ZpYWdlb1VhNEdwNm43TXNhQVJRc29ZYm1vQXp2bDl5TzIweDZEckdkUk9RYXAwczBSTGYKbXB2clJCYkgvSndJbnVGZmRuN0c3QndEMGNIaW5lanBwNDcrdkYwUGZ3S0JnSCsrdVdpVGhuRE9nYUVDeE1UVwp5V1VOZjJlMG5kL0E0dCs1MElEUHlSeG1yRjhjTnBqMzhUaE9EOGZ2NkxkYkNhZXNjYmg2S0NGT3lreUtkYXBsCm9kdXZTVEJCdkZudUFvQUlza3BzNTA0TW1FQ2hPQXhlRVZQT0VITG1iZStEb21NcXJ1SWthaXhqUytKbmhnMHUKVmRXalJDci91NTlLeklvbXN3K1cxeHRnCi0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<ppps></ppps>
	<dhcrelay>
		<interface>wan</interface>
		<agentoption></agentoption>
		<server>192.168.20.4</server>
		<carpstatusvip>none</carpstatusvip>
	</dhcrelay>
</pfsense>
