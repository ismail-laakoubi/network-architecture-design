# Cloud Network Architecture: 2-Tier Web Application 

This project documents the **network design principles** used to build a secure, scalable 2-tier web application (WordPress + MySQL).

The focus is on **Network Isolation**, **Service Discovery (DNS)**, and **Traffic Entry (Load Balancing concept)**.

##  Architecture Diagram

```text
[ Internet ] 
      |
      | (Port 8080)
      v
+----------------------- HOST MACHINE (Gateway) -----------------------+
|                                                                      |
|   +--------------------- Docker Bridge Network ------------------+   |
|   |                                                              |   |
|   |   [ Public Subnet / Tier 1 ]        [ Private Subnet / Tier 2 ]  |
|   |   +------------------------+        +-----------------------+    |
|   |   |                        |   DNS  |                       |    |
|   |   |   Web Server (App)     |------->|   Database (DB)       |    |
|   |   |   (Exposed Port)       |        |   (Internal Only)     |    |
|   |   +------------------------+        +-----------------------+    |
|   |                                                              |   |
|   +--------------------------------------------------------------+   |
|                                                                      |
+----------------------------------------------------------------------+
 Core Networking Concepts
1. Subnetting & Isolation (The Security Layer) 
Instead of a flat network, the architecture is divided into logical zones:

Virtual Network: A dedicated bridge network was created to act as a Virtual Private Cloud (VPC).

Isolation: The Database resides in a "Private Subnet" concept. It has no public ports mapped to the host.

Rule: The Database accepts traffic only from the Web Server within the internal network. Direct external access is blocked by design.

2. Internal DNS (Service Discovery) 
Hardcoding IP addresses (e.g., 172.18.0.2) is brittle because IPs change on restart.

Solution: We utilized Docker's embedded DNS server.

Implementation: The Web Server connects to the database using the hostname mysql-db.

Mechanism: The internal DNS resolver automatically maps mysql-db -> Dynamic Container IP.

3. Traffic Entry & Load Balancing Concept 
Port Mapping (Gateway): The Host machine acts as the entry gateway. Port 8080 on the host is mapped to Port 80 on the container (-p 8080:80).

Scalability: In a production environment, this entry point would be replaced by a Load Balancer (Nginx/HAProxy) that distributes traffic to multiple Web Server replicas, while the Database remains hidden in the private tier.

Designed by [Ismail Laakoubi]










1.  Subnetting (التقسيم): شرحت أنك عزلت قاعدة البيانات ومنعت عنها "Port Mapping"، مما جعلها في "منطقة خاصة" (Private Subnet) افتراضية داخل Docker.
2.  DNS (نظام الأسماء): شرحت كيف استغنيت عن الـ IP واستخدمت اسم `mysql-db`. هذا هو الـ DNS Resolver الداخلي الذي يترجم الاسم إلى IP تلقائياً.
3.  LB/Gateway: شرحت أن الـ `-p 8080:80` هو بمثابة "بوابة الدخول" (Gateway). وأضفت ملاحظة ذكية تقول: "في المستقبل، يمكن استبدال هذه النقطة بـ Load Balancer حقيقي لتوزيع الحمل".



العزل (Subnetting & Isolation):

تقسيم الشبكة إلى منطقتين: منطقة عامة (WordPress) ومنطقة خاصة (MySQL).

قاعدة البيانات "محبوسة" داخل الشبكة ولا تملك أي منفذ خارجي (No Public Port)، مما يجعل اختراقها من الإنترنت مستحيلاً.

التواصل بالأسماء (Internal DNS):

بدلاً من استخدام عناوين IP المتغيرة، نجعل السيرفرات تتحدث مع بعضها باستخدام "الأسماء" (مثل mysql-db).

هذا يثبت مفهوم Service Discovery، حيث يكتشف الويب سيرفر مكان قاعدة البيانات تلقائياً مهما تغير رقم الـ IP الخاص بها.

بوابة الدخول (Traffic Entry / Gateway):

نجعل للسيرفر باباً واحداً فقط للدخول (Port 8080).

هذا يحاكي مبدأ Load Balancer، حيث يتم استقبال الزوار في نقطة واحدة وتوزيعهم داخلياً.





