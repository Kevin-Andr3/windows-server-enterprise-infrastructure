# 🚀 windows-server-enterprise-infrastructure

<p align="center">
  <img src="https://img.shields.io/badge/Windows%20Server%202022-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server 2022" />
  <img src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-1575F9?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer" />
  <img src="https://img.shields.io/badge/VirtualBox-1884FF?style=for-the-badge&logo=virtualbox&logoColor=white" alt="VirtualBox" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Active%20Directory-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Active Directory" />
  <img src="https://img.shields.io/badge/DNS-0052CC?style=for-the-badge&logo=windows&logoColor=white" alt="DNS" />
  <img src="https://img.shields.io/badge/DHCP-0052CC?style=for-the-badge&logo=windows&logoColor=white" alt="DHCP" />
  <img src="https://img.shields.io/badge/GPO-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="GPO" />
  <img src="https://img.shields.io/badge/IIS-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="IIS" />
  <img src="https://img.shields.io/badge/FTP-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="FTP" />
</p>

Este proyecto presenta el diseño e implementación de la infraestructura tecnológica completa para **Syncro S.A.C.** El desarrollo abarca desde el modelado físico de las oficinas y el cableado estructurado, hasta la configuración lógica de enrutamiento dinámico (Cisco) y la administración centralizada de identidad, accesos y servicios web mediante Windows Server 2022.

## 📂 Estructura del Repositorio
<img src="assets/Estructura_Repositorio.JPG" alt="Estructura" width="100%"/>

## 📐 Arquitectura y Distribución del Proyecto

  1. Distribución Física (Layout & Croquis)
  El diseño del cableado estructurado y la distribución de oficinas se planificaron para optimizar la atenuación de señal y garantizar la seguridad del hardware crítico, aislando el cuarto de servidores (MDF) en una zona de acceso restringido.
  <table width="100%">
    <tr>
      <td width="33%" align="center">
        <strong>Primer Piso</strong><br />
        <img src="assets/Plano_PrimerPiso.png" alt="Primer Piso" width="100%"/>
      </td>
      <td width="33%" align="center">
        <strong>Segundo Piso</strong><br />
        <img src="assets/Plano_SegundoPiso.png" alt="Segundo Piso" width="100%"/>
      </td>
       <td width="33%" align="center">
        <strong>Tercer Piso</strong><br />
        <img src="assets/Plano_TercerPiso.png" alt="Tercer Piso" width="100%"/>
      </td>
    </tr>
  </table>
  
  2. Topología Lógica de Red
  La infraestructura de red de Syncro S.A.C. se encuentra segmentada en subredes IP, asignando una red independiente a cada piso o departamento. Esta segmentación permite aislar el tráfico de cada área y mejorar el rendimiento de la red mediante el enrutamiento entre redes directamente conectadas realizado por el router principal.
  <img src="assets/Topologia_Logica.png" alt="Topologia" width="100%"/>

## 🔹 Gestión de Dominios y Servicios (Windows Server 2022)
Se configuró un bosque de dominio bajo la identidad de **syncro.pe**, integrando servicios esenciales para la operatividad y auditoría interna:
  - Active Directory DS (AD DS):
    Estructuración de Unidades Organizativas (OUs) por departamentos (Ventas, Sistemas, etc.). Estandarización y aprovisionamiento de cuentas de usuario y correos corporativos utilizando nomenclaturas profesionales.
    <img src="assets/ActiveDirectory.JPG" alt="AD" width="100%"/>
    
  - DNS (Domain Name System):
    Configuración de Zonas de Búsqueda Directa e Inversa para la resolución de nombres local del dominio syncro.pe y sus subdominios.
     <table width="100%">
        <tr>
          <td width="50%" align="center">
            <strong>Zona Directa</strong><br />
            <img src="assets/DNS_ZonaDirecta.png" alt="Zona Directa" width="100%"/>
          </td>
          <td width="50%" align="center">
            <strong>Zona Inversa</strong><br />
            <img src="assets/DNS_ZonaInversa.png" alt="Zona Inversa" width="100%"/>
          </td>
        </tr>
      </table>
      
  - DHCP (Dynamic Host Configuration Protocol):
    Creación de Ámbitos DHCP (Scopes) segmentados para automatizar la entrega de direccionamiento IP a las VLANs de la empresa (Ventas, Administración, Contabilidad).
    
  - GPOs (Group Policy Objects):
    Hardening de Clientes: Bloqueo de acceso al Panel de Control y a la consola de comandos (CMD) para mitigar riesgos internos en el área de Ventas.
    <img src="assets/GPO_Panel.png" alt="GPO1" width="100%"/>
    Identidad Corporativa: Despliegue masivo automatizado de fondos de pantalla corporativos e historial de seguridad obligatorio en el inicio de sesión.
    <img src="assets/GPO_FondoEmpresarial.png" alt="GPO2" width="100%"/>
    
  - IIS (Internet Information Services):
    Despliegue y hosting local de la intranet corporativa **"www.syncro.pe"** para la comunicación interna y publicación de directivas de la empresa.
     <table width="100%">
        <tr>
          <td width="50%" align="center">
            <strong>Servidor Web</strong><br />
            <img src="assets/IIS_ServidorWeb.png" alt="Servidor Web" width="100%"/>
          </td>
          <td width="50%" align="center">
            <strong>Página Principal</strong><br />
            <img src="assets/PaginaPrincipal_SyncroCargo.png" alt="Pagina Principal" width="100%"/>
          </td>
        </tr>
      </table>
      
  - Intercambio de Correo (MailEnable):
    Se implementó un servicio de correo electrónico mediante MailEnable Standard en Windows Server 2022, permitiendo la recepción y envío de mensajes dentro de la red corporativa.
    <img src="assets/CorreoEmpresarial.png" alt="Correo" width="100%"/>
    
  - Servidor FTP (File Transfer Protocol):
    Implementación de un servidor de archivos seguro con políticas de Aislamiento de Usuarios (User Isolation). Esto garantiza que el personal de cada departamento solo acceda a su respectiva carpeta confidencial, evitando fugas de información.
    <img src="assets/Servidor_FTP.png" alt="FTP" width="100%"/>
    
## 📊 Viabilidad y Retorno de Inversión (ROI)
Este proyecto fue estructurado bajo una visión de ingeniería de negocios. Mediante un exhaustivo análisis presupuestario que consideró costos de hardware, licenciamiento de software y despliegue físico de cableado estructurado, se concluyó que la reducción de pérdidas por tiempos de inactividad operativa garantiza la recuperación total de la inversión (ROI) a partir de la tercera semana del segundo mes de operaciones

## 👥 Autores y Roles en el Proyecto
- Kevin André De la Cruz Villugas
   Rol: Ingeniería de Redes & Sistemas de Servidores
   - Despliegue de Infraestructura Microsoft: Instalación y configuración de Windows Server 2022 como Controlador de Dominio principal (syncro.pe).
   - Gestión de Identidades y Accesos (IAM): Diseño de la estructura de Active Directory (AD DS) mediante Unidades Organizativas (OUs) y automatización de nomenclatura corporativa.
   - Seguridad y Hardening: Creación e implementación de Directivas de Grupo (GPOs) avanzadas para la restricción de consolas (CMD), bloqueo del Panel de Control en terminales vulnerables y despliegue automatizado de entornos de trabajo seguros.
   - Servicios Web y Almacenamiento: Hosting de la intranet corporativa mediante IIS e implementación de un servidor FTP seguro con aislamiento estricto de usuarios.
- Alvaro Luis Suica Salcedo
  Rol: Diseño de Planta, Layout, Direccionamiento IP & Valoración Económica
   - Diseño de Infraestructura Física: Modelado del layout de oficinas en 2D/3D y optimización de espacios para el cuarto de servidores (MDF) y cableado estructurado.
   - Planeamiento de Red: Diseño del esquema de direccionamiento IP e enrutamiento general para los departamentos de la empresa.
   - Servicios Esenciales de Red: Integración nativa de servicios DNS (zonas directas/inversas) y DHCP (configuración de ámbitos y exclusiones por VLAN).
   - Conectividad e Integración Lógica: Configuración en Cisco Packet Tracer de subinterfaces para Inter-VLAN routing y el agente de retransmisión DHCP Relay para enlazar la red Cisco con el servidor Windows.
   - Análisis Financiero: Desarrollo del presupuesto integral del proyecto y cálculo del Retorno de Inversión (ROI) y viabilidad económica del negocio.
