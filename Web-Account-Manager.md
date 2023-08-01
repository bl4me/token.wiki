
In process service `C:\WINDOWS\system32\svchost.exe -k netsvcs -p` Web Account Manager [TokenBroker]:

```
Breakpoint 0 hit
tokenbroker!Windows::Internal::Security::Authentication::Web::CTBOnDemandBrokerClient::LaunchBackgroundTask:
00007ff8`d1002c38 4055            push    rbp
0:001> kb
 # RetAddr               : Args to Child                                                           : Call Site
00 00007ff8`d1002337     : 00000000`00000000 00000000`00000000 00000168`582286c0 00000168`5316a710 : tokenbroker!Windows::Internal::Security::Authentication::Web::CTBOnDemandBrokerClient::LaunchBackgroundTask
01 00007ff8`d100a16e     : 00000168`51f706e0 00000000`00000000 00000168`58be2650 00000000`00000000 : tokenbroker!Windows::Internal::Security::Authentication::TokenBroker::ActivateSilentlyAndGetBuffer+0x2cf
02 00007ff8`d1012a8c     : 00000000`0000000a 00007ff8`f8f8a892 0000004e`cc37e1d0 00000168`512993e0 : tokenbroker!GetTokenSilentlyHelper+0x4e2
03 00007ff8`f995b4b3     : 00000168`51ffc700 00000000`00000482 00000168`47b30160 00000000`00000000 : tokenbroker!Windows::Internal::Security::Authentication::Web::CTokenBrokerInternalFactory::GetTokenSilentlyAndPrimeSSOWithBgInfo+0x6c
04 00007ff8`f995a282     : 00007ff8`e1795042 00000168`51299390 00000168`515bbcf0 00007ff8`e179430e : RPCRT4!Invoke+0x73
05 00007ff8`f98fe1ca     : 00000168`515bbcf0 00000168`5477fb80 00000168`56e9b190 0000004e`cc37e470 : RPCRT4!NdrStubCall2Heap+0x342
06 00007ff8`f98fd494     : 00000168`56e9b190 00000168`5477fb80 0000004e`cc37e470 00007ff8`f8fc7e4b : RPCRT4!NdrStubCall2+0x3a
07 00007ff8`f8fc5f1c     : 00000000`00000000 0000004e`cc37e600 00007ff8`f914f8c8 00000168`515bbcf0 : RPCRT4!NdrStubCall3+0xe4
08 00007ff8`f993a74b     : 00007ff8`00000001 00000168`5477fb80 00000000`00000000 00000168`570ab0a0 : combase!CStdStubBuffer_Invoke+0x7c [onecore\com\combase\ndr\ndrole\stub.cxx @ 1446] 
09 00007ff8`f8f9bad3     : 00000168`5477fb80 00000168`547f1d90 0000cc37`e7fb954e 00000000`00000000 : RPCRT4!CStdStubBuffer_Invoke+0x3b
0a (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!InvokeStubWithExceptionPolicyAndTracing::__l6::<lambda_c9f3956a20c9da92a64affc24fdd69ec>::operator()+0x18 [onecore\com\combase\dcomrem\channelb.cxx @ 1279] 
0b 00007ff8`f8f9b85e     : 00000000`584d1600 0000004e`cc37e5a0 0000004e`cc37e548 5f4c1641`b5a6f1bc : combase!ObjectMethodExceptionHandlingAction<<lambda_c9f3956a20c9da92a64affc24fdd69ec> >+0x43 [onecore\com\combase\dcomrem\excepn.hxx @ 87] 
0c (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!InvokeStubWithExceptionPolicyAndTracing+0xd0 [onecore\com\combase\dcomrem\channelb.cxx @ 1277] 
0d 00007ff8`f8fcaaa6     : 00000168`59cbeb10 00007ff8`f993b1f5 00000168`515bbcf0 00000000`00000000 : combase!DefaultStubInvoke+0x1ee [onecore\com\combase\dcomrem\channelb.cxx @ 1346] 
0e (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!SyncStubCall::Invoke+0x22 [onecore\com\combase\dcomrem\channelb.cxx @ 1403] 
0f 00007ff8`f8f41283     : 00000168`59cbeb10 0000004e`cc37e7f0 0000004e`cc37e758 00000168`56e9b190 : combase!SyncServerCall::StubInvoke+0x26 [onecore\com\combase\dcomrem\ServerCall.hpp @ 781] 
10 (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!StubInvoke+0x23e [onecore\com\combase\dcomrem\channelb.cxx @ 1628] 
11 00007ff8`f8fc133d     : 0000004e`cc37efb0 00000168`56e9b100 00000168`56e9b250 00007ff8`f8fbc298 : combase!ServerCall::ContextInvoke+0x403 [onecore\com\combase\dcomrem\ctxchnl.cxx @ 1423] 
12 (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!CServerChannel::ContextInvoke+0x70 [onecore\com\combase\dcomrem\ctxchnl.cxx @ 1332] 
13 00007ff8`f8f35036     : 00000168`56e9b100 0000004e`cc37eaa0 00000000`00000000 00000168`46ad2520 : combase!DefaultInvokeInApartment+0xad [onecore\com\combase\dcomrem\callctrl.cxx @ 3299] 
14 (Inline Function)     : --------`-------- --------`-------- --------`-------- --------`-------- : combase!AppInvoke+0x245 [onecore\com\combase\dcomrem\channelb.cxx @ 1122] 
15 00007ff8`f900b8cc     : 00007ff8`f9211f00 00000168`584d25c0 00000168`50ec4694 00000168`584d25c0 : combase!ComInvokeWithLockAndIPID+0xaf6 [onecore\com\combase\dcomrem\channelb.cxx @ 2210] 
16 00007ff8`f8f36ff9     : 00000168`01a00070 00000000`00000000 00000168`598f1470 00007ff8`f9154d48 : combase!ThreadInvokeWorker+0x7c4 [onecore\com\combase\dcomrem\channelb.cxx @ 7016] 
17 00007ff8`f9939188     : 00000000`00000000 00007ff8`f9c358d1 0000004e`cc37f2a0 00007ff8`f9937632 : combase!ThreadInvoke+0x9 [onecore\com\combase\dcomrem\channelb.cxx @ 7152] 
18 00007ff8`f991a3a6     : 00000000`00000000 00000000`00000000 0000004e`cc37f380 00000168`468a1200 : RPCRT4!DispatchToStubInCNoAvrf+0x18
19 00007ff8`f9919fd6     : 00000168`50ec4640 0000004e`cc37f380 00000000`00000001 00000000`00000000 : RPCRT4!RPC_INTERFACE::DispatchToStubWorker+0x1a6
1a 00007ff8`f992730f     : 0000004e`cc37f3a0 00000168`56bca570 0000004e`cc37f458 abababab`dededede : RPCRT4!RPC_INTERFACE::DispatchToStubWithObject+0x186
1b 00007ff8`f99268c8     : 00000000`0011f275 00000000`0000000c 00000000`00000000 00000168`46a3d950 : RPCRT4!LRPC_SCALL::DispatchRequest+0x16f
1c 00007ff8`f9925eb1     : 00000000`0000104c 00000168`598f4380 00000000`00000000 00000000`00000000 : RPCRT4!LRPC_SCALL::HandleRequest+0x7f8
1d 00007ff8`f992591e     : 00000000`00000000 00000000`00000000 00000000`00000001 00000168`46a649c0 : RPCRT4!LRPC_ADDRESS::HandleRequest+0x341
1e 00007ff8`f992a032     : 00000000`0000022c 00000168`46a3d950 00000168`46a64ac8 0000004e`cc37f978 : RPCRT4!LRPC_ADDRESS::ProcessIO+0x89e
1f 00007ff8`f9c30330     : 00000001`cc37f780 00000000`00000000 0000004e`cc37f978 00000000`000000a0 : RPCRT4!LrpcIoComplete+0xc2
20 00007ff8`f9c62f86     : 00000000`00000000 00000168`46a64b00 00000000`00000000 00000168`46a327c0 : ntdll!TppAlpcpExecuteCallback+0x260
21 00007ff8`f8cc7614     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : ntdll!TppWorkerThread+0x456
22 00007ff8`f9c626b1     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : KERNEL32!BaseThreadInitThunk+0x14
23 00000000`00000000     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : ntdll!RtlUserThreadStart+0x21
```