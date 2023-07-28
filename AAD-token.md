

# Office
Install Office suite (Word, Excel, Outlook) with `Office 2013-2021 C2R Install + Lite v7.5.0.3 password 2023`
You can find it on Telegram  `Office 2013-2021 C2R Install + Lite v7.5.0.3 password 2023.7z`

Install beta channel if you want to have the symbols available after

https://msrc.microsoft.com/blog/2022/08/microsoft-office-to-publish-symbols-starting-august-2022/

https://learn.microsoft.com/en-us/officeupdates/update-history-beta-channel
> Office Beta Channel versions and builds
> If you're enrolled in the Insider level you get frequent updates with new features and improvements. The following list shows a history of recent Beta Channel versions and builds, with the most recently released build listed first. New builds contain all the updates contained in previous builds.
> To find release notes, see Insider release notes for Office for Windows desktop.
> July 26, 2023
> Version 2308 (Build 16721.20002)

# TokenBroker

Located at 
`C:\Users\admin\AppData\Local\Microsoft\TokenBroker\Cache`
We know how to deal with these DPAPI protected access tokens. As they name imply they are only valid for one hour.

Managed by `c:\windows\system32\Windows.Security.Authentication.Web.Core.dll`

Example of acall stack where winword.exe stores a token:

	0	FLTMGR.SYS	FltpPerformPreCallbacksWorker + 0x37b	0xfffff8030ef4939b	C:\Windows\System32\drivers\FLTMGR.SYS
	1	FLTMGR.SYS	FltpPassThroughInternal + 0xd1	0xfffff8030ef48e21	C:\Windows\System32\drivers\FLTMGR.SYS
	2	FLTMGR.SYS	FltpCreate + 0x30f	0xfffff8030ef7efdf	C:\Windows\System32\drivers\FLTMGR.SYS
	3	ntoskrnl.exe	IofCallDriver + 0x55	0xfffff80310ad3745	C:\Windows\system32\ntoskrnl.exe
	4	ntoskrnl.exe	IopParseDevice + 0x8c3	0xfffff80310fce483	C:\Windows\system32\ntoskrnl.exe
	5	ntoskrnl.exe	ObpLookupObjectName + 0xb47	0xfffff80310f759b7	C:\Windows\system32\ntoskrnl.exe
	6	ntoskrnl.exe	ObOpenObjectByNameEx + 0x1f2	0xfffff80310f74922	C:\Windows\system32\ntoskrnl.exe
	7	ntoskrnl.exe	NtQueryAttributesFile + 0x1c0	0xfffff80310e94ed0	C:\Windows\system32\ntoskrnl.exe
	8	ntoskrnl.exe	KiSystemServiceCopyEnd + 0x25	0xfffff80310c439e5	C:\Windows\system32\ntoskrnl.exe
	9	ntdll.dll	NtQueryAttributesFile + 0x14	0x7ffa2d36f4f4	C:\Windows\SYSTEM32\ntdll.dll
	10	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x8cfc8	0x7ffa0fb85268	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
	11	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x8105b	0x7ffa0fb792fb	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
	12	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x7b137	0x7ffa0fb733d7	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
	13	AppVIsvSubsystems64.dll	VirtualizeCurrentThread + 0x7dc4e	0x7ffa0fb75eee	C:\Program Files\Microsoft Office\root\Office16\AppVIsvSubsystems64.dll
	14	KERNELBASE.dll	GetFileAttributesW + 0x81	0x7ffa2acfc421	C:\Windows\System32\KERNELBASE.dll
	15	KERNELBASE.dll	PathFileExistsW + 0x2b	0x7ffa2ad077db	C:\Windows\System32\KERNELBASE.dll
	16	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::StoredObjectInfo::OpenFileForAccess + 0x156	0x7ffa0cfb67e6	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	17	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::StoredObjectInfo::WriteBytes + 0x106	0x7ffa0cfb6506	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	18	Windows.Security.Authentication.Web.Core.dll	WriteTokenCacheEntry + 0xcf	0x7ffa0cfabb4b	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	19	Windows.Security.Authentication.Web.Core.dll	SetCachedTokenResponses + 0x4e2	0x7ffa0cfaa562	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	20	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::Security::Authentication::TokenBroker::AddWebTokenResponsesToCache + 0x26b	0x7ffa0cfa894b	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	21	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::WriteTokenResponseCache + 0x2c2	0x7ffa0cfa13c2	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	22	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoClientHeavyWork + 0x697	0x7ffa0cfa0a07	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	23	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebTokenRequestResultOperation::DoWork + 0x86	0x7ffa0cf9e8d6	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	24	Windows.Security.Authentication.Web.Core.dll	<lambda_61d67db8f544e462467cca7e2ca25af9>::operator()<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult> > + 0x9f	0x7ffa0cfcf373	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	25	Windows.Security.Authentication.Web.Core.dll	?Run@?$COperationLambdaVar@$00V<lambda_61d67db8f544e462467cca7e2ca25af9>@@V?$CMarshaledInterfaceResult@UIWebTokenRequestResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@$$V@Internal@Windows@@UEAAJW4AsyncStage@23@JAEAV?$CMarshaledInterfaceResult@UIWebTokenRequestResult@Core@Web@Authentication@Security@Windows@@@23@@Z + 0x19	0x7ffa0cfcfe29	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	26	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x84	0x7ffa0cfb81b4	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	27	SHCORE.dll	SHTaskPoolQueueTask + 0x227	0x7ffa2d1883a7	C:\Windows\System32\SHCORE.dll
	28	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x90	0x7ffa0cfc5a40	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	29	Windows.Security.Authentication.Web.Core.dll	Microsoft::WRL::AsyncBase<Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Microsoft::WRL::Details::Nil,1,Microsoft::WRL::AsyncOptions<-1,0,&GUID_CAUSALITY_WINDOWS_PLATFORM_ID,2> >::Start + 0x81	0x7ffa0cfb84a1	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	30	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::MakeAsyncHelper<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::WebTokenRequestResult *>,Windows::Internal::INilDelegate,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Internal::ComTaskPoolHandler,Microsoft::WRL: + 0x6f	0x7ffa0cf87bbf	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	31	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::MakeStagedAsyncOperation<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IWebTokenRequestResult>,Windows::Security::Authentication::Web::Core::WebTokenRequestResult * __ptr64,Windows::Internal::ComTaskPoolHandler,<lambda_61d67db8f544e462467cca7e2ca25af9> > + 0x58	0x7ffa0cfcf7bc	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	32	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CWebAuthenticationCoreManager::GetTokenSilentlyAsync + 0x4c3	0x7ffa0cf92943	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	33	Windows.Security.Authentication.Web.Core.dll	Windows::Security::Authentication::Web::Core::CCoreFindAllAccountsOperation::DoWork + 0x2dd	0x7ffa0cfbe29d	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	34	Windows.Security.Authentication.Web.Core.dll	<lambda_af9c0611c209d8108abc0f1f3f243782>::operator()<Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IFindAllAccountsResult> > + 0x6a	0x7ffa0cfcec9a	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	35	Windows.Security.Authentication.Web.Core.dll	?Run@?$COperationLambdaVar@$00V<lambda_af9c0611c209d8108abc0f1f3f243782>@@V?$CMarshaledInterfaceResult@UIFindAllAccountsResult@Core@Web@Authentication@Security@Windows@@@Internal@Windows@@$$V@Internal@Windows@@UEAAJW4AsyncStage@23@JAEAV?$CMarshaledInterfaceResult@UIFindAllAccountsResult@Core@Web@Authentication@Security@Windows@@@23@@Z + 0x19	0x7ffa0cfcfe59	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	36	Windows.Security.Authentication.Web.Core.dll	Windows::Internal::AsyncOperation<Windows::Foundation::IAsyncOperation<Windows::Security::Authentication::Web::Core::FindAllAccountsResult *>,Windows::Foundation::IAsyncOperationCompletedHandler<Windows::Security::Authentication::Web::Core::FindAllAccountsResult *>,Windows::Internal::CMarshaledInterfaceResult<Windows::Security::Authentication::Web::Core::IFindAllAccountsResult>,Windows::Internal::ComTaskPoolHandler,Windows::Internal::INilDelegate,Microsoft::WRL:: + 0x84	0x7ffa0cfb7d24	C:\Windows\System32\Windows.Security.Authentication.Web.Core.dll
	37	SHCORE.dll	WorkThreadManager::CThread::ThreadProc + 0x26a	0x7ffa2d1892ba	C:\Windows\System32\SHCORE.dll
	38	SHCORE.dll	WorkThreadManager::CThread::s_ExecuteThreadProc + 0x22	0x7ffa2d188126	C:\Windows\System32\SHCORE.dll
	39	SHCORE.dll	<lambda_9844335fc14345151eefcc3593dd6895>::<lambda_invoker_cdecl> + 0x11	0x7ffa2d187f31	C:\Windows\System32\SHCORE.dll
	40	KERNEL32.DLL	BaseThreadInitThunk + 0x1d	0x7ffa2bdf26ad	C:\Windows\System32\KERNEL32.DLL
	41	ntdll.dll	RtlUserThreadStart + 0x28	0x7ffa2d32aa68	C:\Windows\SYSTEM32\ntdll.dll



# The story

I was Burping my Windows 10 VM and notice these HTTP request and response:


# Windbg preview bundle
`https://windbg.download.prss.microsoft.com/dbazure/prod/1-2306-12001-0/windbg.msixbundle`


	POST /common/oauth2/token HTTP/1.1
	Host: login.microsoftonline.com
	Cookie: fpc=AtLuqEC-PtVLkkIVRkfbtB_XtSa6AQAAAKThUdwOAAAA
	Accept: */*
	Content-Type: application/x-www-form-urlencoded
	Client-Request-Id: 5b73e11c-2713-44a6-8e04-eb9e249e9a14
	Tb-Aad-Device-Family: 3
	Tb-Aad-Env-Id: 10.0.19041.3155
	Accept-Language: en-US
	Accept-Encoding: gzip, deflate
	User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19045
	Content-Length: 239
	Cache-Control: no-cache
	Connection: close

	grant_type=srv_challenge&windows_api_version=2.0.1&client_id=d3590ed6-52b3-4102-aeff-aad2292ab01c&redirect_uri=ms-appx-web%3a%2f%2fMicrosoft.AAD.BrokerPlugin%2fd3590ed6-52b3-4102-aeff-aad2292ab01c&resource=https%3a%2f%2fofficeapps.live.com


	POST /common/oauth2/token HTTP/1.1
	Host: login.microsoftonline.com
	Cookie: fpc=AtLuqEC-PtVLkkIVRkfbtB8; x-ms-gateway-slice=estsfd; stsservicecookie=estsfd
	Accept: */*
	Content-Type: application/x-www-form-urlencoded
	Client-Request-Id: abafcfbe-af22-4bc7-af67-facccb986d31
	Return-Client-Request-Id: true
	Tb-Aad-Device-Family: 3
	Tb-Aad-Env-Id: 10.0.19041.3155
	Accept-Language: en-US
	Accept-Encoding: gzip, deflate
	User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.102 Safari/537.36 Edge/18.19045
	Content-Length: 2969
	Cache-Control: no-cache
	Connection: close

	grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer&request=eyJrZGZfdmVyIjoyLCJjdHgiOiJqSXNSWEtmeFhBbkpURTZESVF2enhwdXV0R0x2V0JwZyIsImFsZyI6IkhTMjU2In0.eyJ3aW5fdmVyIjoiMTAuMC4xOTA0MS4zMTU1IiwidGJpZHYyIjoiQUFFR0FRRFBzRU9RbittTEZVdForQVQ3MXdTSG9Vdk5IMW9IcWJDZis5YzRXbWtnbmxYelNGcFR4Q3dwWmoxOEFxRXJXRjAxbW9ZbEhROG9OQzJUREVOQzJHN1VBMUR1RE9zUGxVYVRHb0c0Z0g4SGx1Sll1aEE5cTZ4K1grZjA2RktSYWpqUmxCNGpwZzVcL3ZQY0FGUGZ4WUlzWG1FcURZUnR4M1lvMnBoZlNZdjRMbjVTeFordW5ybHVHYXErQmNrZm1oNkpSdVI1WXYwMkZjaktaYnVtbjJIRk9tbU1uOGh1XC90ektJSCtrSDkzbGFYbHJFYlpSbXF5VXI2bXdGdlhcL2txM2E4bkFqRjdvM1ZYWTJUeFwvK2l4eGx4MHYwTCtDeWFVcUlKZGYzbkUyOUJZWnd0K1pXTHZTNEhzQnZ0N2pGbWpzK09SUjBRaUhKbno4XC8xT2tNMDJ4Z2xBd0VBQVE9PSIsInNjb3BlIjoib3BlbmlkIGF6YSIsInJlc291cmNlIjoiaHR0cHM6XC9cL2FjdGl2aXR5Lm1pY3Jvc29mdC5jb20iLCJyZXF1ZXN0X25vbmNlIjoiQXdBQkFBRUFBQUFDQU96X0JRRDBfeGtJQXZqc3ZmMnZPNjNkSElITklIZXRMVU9pZmxBN05MTFBQNlZVbnRTWklRRTJxRENKUlFvYWpka0pjTFVlQWsxMGdCMkZnNGV2QnZyODd3a1VSS1VnQUEiLCJyZWZyZXNoX3Rva2VuIjoiMC5BU3dBSl9aU1U4SG5rRUNwb0F2THhQSE0xcUpoaHliekE5OUFpb3ZEMnlRVVcyc3NBR0EuQWdBQkFBQUFBQUQtLURMQTNWTzdRcmRkZ0pnN1dldnJBZ0RzX3dRQTlQOHVTX1Y0SVFqdEtDa3BTSjZuUHNLVzJiMlM0VzNVRWFOdE5lVDlZLWFra29IYy1BNkJaODZDd3ZybF9QeEFPYVBBTnVGLUJNeU5kX1FGdk9OSkJycm1PZ0Y3N3dTOFhMaXNsU0VVd0hzSGVwQlROU0pUMEhNb2ZxTDNWWGRRN25iVXVrU2l4MDJ0dl9TaHkzYVkxX3hyZWNHYndkWDRsV1IyS21jeXlMczV4TWw2YUx2aUtZNDdaZF9fRkNIYXdtb0pYMUV6NU1Qa0szbktTOGt4VlJvZlg0czUwSFlqaUZ0QVFKYXJ4aHBFX0gtRkhkV3E4S1k2N3Yza3dFZ3Vmdi1zdDJ5ckFtNkx5RTZXdG4wTWtCbHRMcWpQdHNOdmU3bl9JR0dQT2FsWHFsck1QTkhpUEdHdVJkeW9YeTVROEVTMlE1MGFOYjlnQlREcEpiRmxMRGE1bzhKVXJOMUZFdTEyN2VlMGtSRlpNdVVTUFB0YlhkdDBWUHhOd3Q4ZlFpeDJGMWxLeDZldmZrVm1GU29RU0NTdk5mNmJtc3haRVI2OWRnZ3F1TnlocWw5VFVvZkxKSDN4QTVHVjdPT1ZFek9WM1hXOXNpZHJ6a0ZDQmlwZGZOUWxnWkNidEJZNlBSY2YwTndZYm8xdTJ6NFY3bWhzSDZkRlFnQlFDSjlkMkFGREhBMjNySV9ySUhNWmlhQ1RsRjdYbE9aQUtoYlpzNXA3dVlxZE9xVDFfNDdaRE5PWU5RaFRqazBiYUtnbTlWcWJ0WUJnUThPdFMyVTNFVHY5U3VQTjdTYmxpNFhxUjJDOUMyT2ZVbEpsVVZfWXltcm5VQ1ZVMFlFVGFsTFBKOTU1bU5qWU5zTl95dHVnS0hQcVFSa3NJYTVzU0NIT3IxNS1TNXB4R1BrQXNDOVdpZ2NTZWhhTm5qQ3AzYl8wdGx6X2REcWsySTd1X0NXN2xmY1MtMFVQN2tLaVJfcGRwenNtQXF0RTNIRWNabmlCVnJyM25ERU9mZ3lINVQ4VkdyRkxVc1NvdEdpUHRmT21zdFNFNElSWmNZWnU3ckp5dFBsNmYwcWxSdVFrZDJvdEZQZnluR1NIOHBNT21BZGwwRVFaRU81eGUtZ1g1azlHWldKdVV6SndjWG1OaFU0MmVJUGlFY2NVWFpxQ2NpLThneGt4ek44OU83RGpoZVpDZUtMLUxyOXZkVEJQd3lkbDhBYXBxSTFKSGJRZzlfOGctYUtZNmpmLS1jYjFPaVBmN2x2WEN3cDNHdTd4NXp0ZnJUQU52QjEtWndOakM1TVZLZGs4aHNkZmtIcXFQUndyZ2YzT1BDVU56enpWQkNfbmd0MFNLblZVMnpDWnppTXFvTTZLX0IyY0tGV01SbjJXOFhHeTM2b3pDdGx4b0FCNzE3bWhqS2NCRGdQbkVjNXlDbkw0eVZSbVJDdC1mdDN1SlppRCIsInJlZGlyZWN0X3VyaSI6Im1zLWFwcHgtd2ViOlwvXC9NaWNyb3NvZnQuQUFELkJyb2tlclBsdWdpblwvZWNkNmI4MjAtMzJjMi00OWI2LTk4YTYtNDQ0NTMwZTVhNzdhIiwiaXNzIjoiYWFkOmJyb2tlcnBsdWdpbiIsImdyYW50X3R5cGUiOiJyZWZyZXNoX3Rva2VuIiwiY2xpZW50X2lkIjoiZWNkNmI4MjAtMzJjMi00OWI2LTk4YTYtNDQ0NTMwZTVhNzdhIiwiYXVkIjoibG9naW4ubWljcm9zb2Z0b25saW5lLmNvbSJ9.gDPqui5NFkFwhudywqedK2C0BRj_4jl9oj50WMZKnZc&client_info=1&windows_api_version=2.0.1
