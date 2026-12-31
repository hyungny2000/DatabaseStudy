---
source: http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#OPTCH282
---
1 Introduction to OPatch and Patching

Product Compatibility:

This book applies to all Database 12.x, Enterprise Manager 12c/13c, and Fusion Middleware 12.x releases.

OPatch consists of patching utilities that help ensure your Oracle software stays current and secure. The utilities are:

		**OPatch**: A Java-based utility that enables the application and rollback of patches to Oracle software.
	

1. Perform pre-patch checks.
	

		Apply the patch
	
		Start and stop the running servers.
	
		Perform post-patch checks.
	
		Roll back patches when patch deinstallation is required.
	

		**OPatchauto -binary**: A patch application tool that applies a single patch on a selected Oracle home. OPatchauto -binary patches only one Oracle home per session.
	

These utilities provide you with the flexibility to analyze, troubleshoot, and patch an individual GI (Grid Infrastructure)/RAC (Real Application Cluster) home environments.

For large-scale IT environments, patching individual product (e.g., Fusion Middleware) homes may not be practical since patching large numbers of targets manually is both monotonous and error prone. To maintain and deploy Oracle patches across many targets across your organization, you can use Enterprise Manager Cloud Control's patch automation capability. For more information about Enterprise Manager's patch management solution, see the "Patching Software Deployments" in the [_Oracle® Enterprise Manager Lifecycle Management Administrator's Guide_](http://docs.oracle.com/cd/E24628_01/em.121/e27046/toc.htm).

This chapter covers the following introductory and overview topics:

		[Overview of the Patch Process](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABCJGHD)
	
		[OPatch Integration with Other Oracle Software](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABEIAHI)
	
		[Who Should Use OPatch?](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABFJDEH)
	
		[How to Access the OPatch Utilities](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABCJDED)
	

The patch process is not always straight forward as there are numerous factors that determine which software patches you need and how these patches should be applied. For example, the types of Oracle software installed on each target, software versions, or platforms on which the software is running are just a few.

## 1.1 Overview of the Patch Process

Regardless of your environment's patching requirements, the basic patching methodology is the same. The normal patching workflow can be broken down into the following nine steps shown in the following figure.

Figure 1-1 Patch Process Overview - Process Flow

![[patch-process.gif|624]]

### 1.1.1 Obtaining the Patches You Need

As shown in [Figure 1-1, "Patch Process Overview - Process Flow"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABEIFEI), the first step is to determine what patches you need. You may find out about required patches from blogs, Oracle Technology Network (OTN), Service Requests, Knowledge Articles, Oracle documentation, or any number of other sources. However, the single source of truth for patching is the Oracle Support Web site—My Oracle Support (MOS).

`[https://support.oracle.com](https://support.oracle.com/)`

From here, you have access to interactive support tools and information that simplify searching for and obtaining the requisite patches for your Oracle environment. You can find complete documentation about MOS at the following location:

`<http://docs.oracle.com/cd/E25290_01/index.htm>`

Figure 1-2 My Oracle Support Main Page

![[mos_overview.gif|1165]]

My Oracle Support contains many features and capabilities that are grouped under tabs across the top of the application. Of primary interest is the **Patches and Updates** tab shown in the following figure.

Figure 1-3 MOS Patches and Updates

![[mos_patch.gif|1161]]

From this page, you can search for the desired patch based on a specific configuration. One particularly useful search feature is the Recommended Patch Advisor. The Recommended Patch Advisor lets you find recommended and mandatory patches for standalone products, product combinations, or products for a product stack. For example, using the Recommended Patch Advisor, you search for patches for the following product:

		Product: Oracle Database
	

		Release: 11.2.0.2.0
	
		Platform: Linux x86-64
	

This search returns the following results:

![[mos_patch_search.gif|1037]]

By clicking on patch 14727315 (PSU) you are taken to the patch page where you can view bugs resolved by this patch, related Knowledge Articles, or view a generic patch README.

![[mos_patch_page.gif|1313]]

From this page, you also complete **Step 2** of the patching workflow—Download the patch to your local system. The following list summarizes sources from which you can obtain patches.

		**Oracle Support Services**: If you are working directly with an Oracle Support engineer, you may be provided with a diagnostic patch or an interim patch.
	
		**My Oracle Support**: As part of your regular patch maintenance schedule, you can obtain all patches from My Oracle Support:
	
	`[https://support.oracle.com](https://support.oracle.com/)`
	
	Once you log in, click the **Patches & Updates** tab to begin your patch search. My Oracle Support offers several patch download options and automated tools to help you keep current with patches. See the Patches & Updates Web-based help for more information:
	
	<http://docs.oracle.com/cd/E25290_01/doc.60/e25224/patchesupdates.htm#CJAGJJGI><http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm>
	
		**Oracle Technology Network**: Some Oracle software may be distributed through the Oracle Technology Network:
	
	<http://www.oracle.com/technetwork/indexes/downloads/index.html>
	

Types of Oracle Patches

Oracle regularly makes patches available to upgrade features, enhance security, or fix problems with supported software. The major types of patches are:

		**Interim patches** - contain a single bug fix or a collection of bug fixes provided as required
	
		**Interim patches for security bug fixes** - contain customer-specific security bug fixes
	
		**Diagnostic patches** - intended to help diagnose or verify a fix or a collection of bug fixes
	
		**Bundle Patch Updates (BPUs)** - a cumulative collection of fixes for a specific product or component
	
		**Patch Set Updates (PSUs)** - a cumulative collection of high impact, low risk, and proven fixes for a specific product or component and Security Patch Updates
	
		**Security Patch Updates (SPU)** - a cumulative collection of security bug fixes. SPUs were formerly known as Critical Patch Updates (CPU).
	
		**System Patch** - contains several sub-patches in a format that can be used by OPatchAuto.
	
		**Merge Label Request (MLR)** - a _merge_ of two or more fixes. MLR creation requires a _label_ for the new set of merged code and a Patch Set Exception
	

### 1.1.2 Applying the Patch to the Desired Targets

Now that you have the requisite patch, you determine which targets in your environment need to be patched (Step 3 in the patching workflow) and then apply the patch to each target (Step 4). Step 4 is where the OPatch utilities come into play. See [Figure 1-1, "Patch Process Overview - Process Flow"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm#BABEIFEI) to view the complete patching workflow.

Note:

Ensure that you have the latest version of OPatch. For more information, see ["Obtain the Latest OPatch Utility."](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/patch_application.htm#CJHDCEAJ)

#### 1.1.2.1 Manual Patching

Using OPatch, you follow the generic instructions in the patch README. You can view the patch README bundled with the patch or directly from the MOS page for the patch in question.

You are required to read the linked support documentation and fill in the details of your specific configuration before you can implement any of the commands or add them to custom install scripts. Although this method is laborious, it provides you with a great deal of diagnostic capability and control if patch conflicts arise. See [Chapter 2, "Binary Patching Using OPatch."](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/patch_application.htm#CJHCIBGE)

#### 1.1.2.2 Configuration Patching

OPatchAuto performs end-to-end configuration patching. Configuration patching is the process of patching a target based on its configuration. By incorporating the site configuration information into the patch process, OPatchAuto is able to simplify patching tasks by automating most of the steps.

See [Chapter 3, "Concepts of Multi-Node Patch Orchestration Using OPatchAuto"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/configuration_patching.htm#BABDBDFB) for more information.

## 1.2 Patching with Enterprise Manager

As useful as the OPatch utilities are, by themselves, they are limited in their ability to apply patches to large numbers of targets because they patch one GI/RAC home at a time. This could be challenging and time consuming in large, heterogeneous IT environments.

In order to handle large-scale patching, Oracle provides a new patch management solution that integrates OPatch with Enterprise Manager Cloud Control 12_c_. Enterprise Manager's tight integration with My Oracle Support (MOS) allows you to view patch recommendations, search patches, and roll out patches from a single user interface. In addition, Enterprise Manager's advanced Patch Plan feature provides you with a complete, end-to-end orchestration of the patching workflow. Automating the selection of deployment procedures and analysis of patch conflicts greatly reduces manual effort required to patch complex IT environments.

Enterprise Manager integrates both OPatch and My Oracle Support for downloading and applying patches. See the following documentation for information:

		See "Part VII: Patch Management" in the [_Oracle® Enterprise Manager Lifecycle Management Administrator's Guide_](http://docs.oracle.com/cd/E24628_01/em.121/e27046/toc.htm):
	
	<http://docs.oracle.com/cd/E24628_01/em.121/e27046/part_patching.htm#BGBJFJBG><http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm>
	

		See the "Patching Enterprise Manager" chapter in the [_Oracle® Enterprise Manager Cloud Control Administrator's Guide_](http://docs.oracle.com/cd/E24628_01/doc.121/e24473/toc.htm):
	
	<http://docs.oracle.com/cd/E24628_01/doc.121/e24473/patching.htm#CHDEBABC><http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm>
	
		Automation of patch conflict resolution and deployment through EM 12c. (Webcast)
	
	<https://support.oracle.com/epmos/faces/DocumentDisplay?_afrLoop=441420602917&id=1533881.1&_afrWindowMode=0&_adf.ctrl-state=9b136mq35_4>
	

## 1.3 Who Should Use OPatch?

While OPatch is integrated with many Oracle product installations, you may still find that you need to use the OPatch directly. The core OPatch tool is used directly by admins as part of manual patching. OPatchAuto invokes OPatch, so an understanding of core OPatch is useful. OPatch is also useful for conflict detection and resolution as well as troubleshooting.

Note:

Before performing any patch task, _always_ read the patch README file for any special patching instructions.

You can use the OPatch utilities if your administrative tasks require you to:

		Report on installed products and patches.
	

		Apply one or more patches.
	
		Roll back the application of one or more patches.
	
		Detect conflicts among incoming patches and between it and previous patches that have been applied. OPatch suggests the best options to resolve a conflict.
	

## 1.4 What's Covered in this Guide

This document describes how to use these patching utilities and covers the following topics:

Note:

Recommendation of what tool to use when is stated in the README of the given patch. Always start with the README.

		[Chapter 2, "Binary Patching Using OPatch"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/patch_application.htm#CJHCIBGE) - Describes the basic functions of the core opatch tool, that applies patches to an Oracle Home.
	

		[Chapter 3, "Concepts of Multi-Node Patch Orchestration Using OPatchAuto"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/configuration_patching.htm#BABDBDFB) - Recommended for administrators who wish to apply GI-RAC or Exadata patches to GI node in one shot via an orchestration tool.
	
		[Chapter 8, "Troubleshooting OPatch."](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/troubleshooting_opatch.htm#CBHGEHHG)
	
		[Appendix A, "OPatch Syntax and Commands"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_commands.htm#CIHEGBFJ)
	
		[Appendix B, "OPatchAuto Syntax and Commands"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatchauto_commands.htm#CHDGDEII)
	

With these patching tools, you can design and implement a patch plan based on the configuration of your Oracle products.

Note:

Before patching any Oracle product, always check the product documentation for patching instructions.

## 1.5 OPatch Integration with Other Oracle Software

In addition to Enterprise Manager, many Oracle software products have integrated the OPatch utilities to provide for a seamless and efficient patching task. Depending on the application, the call to the OPatch utility may be transparent, and all patching activity is maintained within the respective application.

These applications listed below have integrated OPatch into their respective environments. Always check the user documentation for any patching instructions before applying a patch.

Fusion Middleware/Fusion Applications

Other Oracle products, such as Fusion Middleware and Fusion Applications, integrate OPatch and may require different interaction to apply a particular patch. Refer to the following documentation:

		Section 2.3 "OPatch in a Fusion Middleware Environment" in the _Oracle® Fusion Middleware Patching Guide_:
	
	<http://docs.oracle.com/cd/E23943_01/doc.1111/e16793/opatch.htm#PATCH159>
	

		Section 3 Applying the Latest Oracle Fusion Middleware Patch Set in the _Oracle® Fusion Middleware Patching Guide_:
	
	<http://docs.oracle.com/cd/E23943_01/doc.1111/e16793/patch_set_installer.htm><http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm>
			Section 3 Using Oracle Fusion Applications Patch Manager in the Oracle® Fusion Applications Patching Guide:
		
		<http://docs.oracle.com/cd/E29505_01/fusionapps.1111/e16602/applypatches.htm#CIHBDCBE><http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_overview.htm>
		

## 1.6 How to Access the OPatch Utilities

With OPatch integrated in many Oracle products, the utility is automatically installed when you install the respective product (for example, Enterprise Manager). The patching tools are installed in the following directories:

		OPatch - `$ORACLE_HOME/OPatch/opatch`
	

		OPatchAuto - `$ORACLE_HOME/opatch/opatchauto`
	

See [Appendix A, "OPatch Syntax and Commands,"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatch_commands.htm#CIHEGBFJ) and [Appendix B, "OPatchAuto Syntax and Commands"](http://docs.oracle.com/cd/E24628_01/doc.121/e39376/opatchauto_commands.htm#CHDGDEII) for a complete list of commands and options supported by OPatch utilities.
