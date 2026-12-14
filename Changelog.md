# Changelog

- 2026-12-14
  - Release v2.4.0
  - Security: leave `UnsafeUserParameters` at `0` on the agent. Earlier
    instructions said to set it to `1`, which is not needed (the counters use
    the built-in perf_counter_en[] item) and lets anyone who can create an item
    for the host, or query the agent from an allowed server address, run
    commands as LocalSystem through the hyperv.discovery.vmdetails[] key. If
    you followed the old instructions, set it back to `0` and restart the
    agent. The script now also rejects a VM ID that is not a GUID.
  - hyper-v.conf starts PowerShell with `-NoProfile -NonInteractive`, so no
    profile scripts run in the agent's context and startup is a bit faster.
    Redeploy hyper-v.conf and hyper-v-monitoring2.ps1 to pick this up.
  - ZabbixAgentScriptSigner.ps1: stops before trusting the certificate if the
    script did not end up signed by it, creates the private key as
    non-exportable, and only reuses a certificate whose subject matches
    exactly.
  - README: guidance on protecting the script's folder when it is not under
    Program Files, and on relaxing the execution policy per command line
    instead of machine-wide.
  - Release workflow: actions pinned to commit SHAs, third-party zip action
    replaced by the runner's zip.
  - The host memory pressure triggers no longer flap around 80% (#73). They
    looked at the last value only, and with the item polled every minute a
    host hovering near the threshold opened and closed a problem on every
    crossing. They now fire when the pressure has stayed at or above the
    threshold for a whole period: new macros
    {$HYPERV.HOST.MEMORY.PRESSURE.WARN} (80), {$HYPERV.HOST.MEMORY.PRESSURE.HIGH}
    (100) and {$HYPERV.HOST.MEMORY.PRESSURE.PERIOD} (10m). Thresholds and
    trigger names are unchanged, so actions matching on them keep working.
    Template-only change: re-import the host template, the script is not
    affected.
  - The 'Hyper-V Average memory pressure' item had the description of a CPU
    counter; it now describes memory pressure.

- 2026-12-11
  - Release v2.3.0
  - Replication alerts now say why. The script reads Hyper-V's replication
    health messages (what Hyper-V Manager shows under "View Replication
    Health", e.g. why replication was suspended) into the new field
    {#VM.REPLICATION.HEALTH.DETAILS}. Both templates get a 'Replication health
    details' text item, and the replication health Critical/Warning triggers
    and the host template's 'suspended' / 'resynchronize suspended' triggers
    show it as operational data, so it reaches notifications through
    {EVENT.OPDATA}. The text is written by Windows in the host's language.
    Requires the updated hyper-v-monitoring2.ps1 on every Hyper-V host;
    with the old script the details item just stays empty.
  - Those health messages only say *that* replication is delayed or
    suspended. The reason (a resized primary disk, an unreachable replica
    server, a backup clashing with replication, ...) is only in the
    Microsoft-Windows-Hyper-V-VMMS-Admin event log, so the script now reads
    its errors and warnings, once per run, and maps them to VMs by VM id.
    The window is 24 hours; while a VM's replication is Warning or Critical
    it reaches back to an hour before the last successful replication (at
    most 7 days), because a suspended replication logs nothing new and the
    cause would otherwise age out. The new field {#VM.EVENTS} lists each
    event id once with count, last occurrence and message, newest first, cut
    at 4000 characters; the newest event alone is often just a follow-up
    error. Both templates get a 'Hyper-V events' text item, and the
    replication triggers show it in their description, so a notification
    that includes {TRIGGER.DESCRIPTION} carries the reason. Hyper-V logs on
    the side that hit the problem: check the primary and the replica VM.

- 2026-11-17
  - Release v2.2.0
  - The trigger 'VM status is not normal' no longer fires during planned
    operations. Hyper-V reports backups, checkpoint handling, storage
    migration, export, import and move in the VM status, so nightly backups
    raised a problem for every VM. Statuses matching the new macro
    {$VM.STATUS.IGNORE}, a regular expression, are ignored (#67). The default
    covers the English status texts; on Hyper-V hosts in another language add
    the localized wording to the macro.
  - The same trigger now waits until the status has been abnormal for
    {$VM.STATUS.DELAY}, 45m by default, which is two polls in a row. A real
    fault therefore alerts one poll later than before. Set the macro to 1m to
    get the old behaviour, an alert on the first abnormal poll.
  - Disk latency triggers are configurable. The thresholds were fixed at 15 ms
    and 25 ms; they are now the macros {$VM.DISK.LATENCY.WARN} (0.015) and
    {$VM.DISK.LATENCY.HIGH} (0.025), in seconds, and {$VM.DISK.LATENCY.CHECK}
    set to 0 switches both triggers off (#65). The triggers were renamed to
    'Disk ... latency warning (> ... s)' and 'Disk ... latency high (> ... s)',
    which matters if an action filters on the old trigger names.
  - Fragmentation and dynamic disk allocation thresholds are macros as well:
    {$VM.DISK.FRAGMENTATION.WARN} / .AVERAGE / .HIGH (20 / 50 / 80 percent)
    and {$VM.DISK.ALLOCATED.WARN} / .FULL (80 / 99 percent). These trigger
    names now show the configured threshold too; 'Dynamic disk ... 100%
    allocated' became 'Dynamic disk ... over 99% allocated'.
  - {$VM.DETAILS.INTERVAL} defaults to 29m instead of 10m, the same interval
    the Hyper-V Host template uses. On a host with 20 VMs the old default
    started a PowerShell every 30 seconds. VM state, configuration and
    checkpoint data on the VM hosts now refresh every 29 minutes; set the
    macro back to 10m if you need the faster refresh.
  - Items that were polled every 5 minutes are polled every 7 minutes: the 21
    disk counters per disk in the VM Guest template, and the five hypervisor
    counters and the VMMS service state in the Hyper-V Host template. An odd
    interval drifts against jobs on a fixed schedule such as hourly backups
    or 5 minute replication instead of always coinciding with them.
  - Re-import both templates. The script is unchanged.

- 2026-11-17
  - Release v2.1.2
  - The guest IP item could show a warning text instead of an address. On some
    hosts the deprecated KVP value NetworkAddressIPv4 holds "The following
    Msvm_KvpExchangeDataItem.Name keys are deprecated: ..." rather than being
    empty, and 2.1.1 fell back to that value when the network adapters reported
    no IPv4 address. The fallback now only accepts real IPv4 addresses (#63).
    Needs the updated hyper-v-monitoring2.ps1 on the Hyper-V hosts.
  - 'VM Network Legacy Adapters Discovery' became unsupported on every VM
    without a legacy adapter, with "no data matches the specified path". Both
    adapter discovery rules now discover nothing instead of failing when their
    filter matches no adapter (#62). Re-import the VM Guest template.
  - The adapter items 'VLAN mode' and 'VLAN allowed list' were numeric but
    receive text such as "Untagged" or "1-10,20", so they were unsupported on
    regular adapters. They are character items now, as they already were for
    legacy adapters (#64). Re-import the VM Guest template.
  - README: the agent on the Hyper-V host needs active checks (ServerActive) for
    the Host template and passive checks for the VM Guest template, the F.A.Q.
    said passive only. Template file names in the Usage section corrected (#66).

- 2026-11-17
  - Release v2.1.1
  - Guest inventory (OS name, version, build, FQDN, integration services
    version, IP) was empty on every host. The script queried the KVP data in a
    malformed CIM namespace - the backslashes of root\virtualization\v2 had
    been lost - and the failing query was silent. Thanks to sokolum (#60).
  - The guest IPv4 address is now read from the VM's network adapters
    (Get-VMNetworkAdapter IPAddresses) instead of the KVP value
    NetworkAddressIPv4, which no longer comes back on Windows Server 2025
    hosts. IPv6 addresses are left out, several IPv4 addresses are joined with
    "; ". The KVP value is still used when the adapters report no address.
  - Needs the updated hyper-v-monitoring2.ps1 on the Hyper-V hosts. The
    templates only changed their version number, re-importing them alone
    fixes nothing.
  - Expect the 'Hyper-V: no heartbeat from <VM>' trigger to become active. It
    only fires for guests that report an OS name over KVP, and since that field
    was always empty in 2.1.0 the trigger could never fire. With the fixed
    script it works as intended, so a guest with a real heartbeat problem can
    alert for the first time. Set {$VM.HEARTBEAT.CHECK} to 0 on a VM host to
    switch the check off for that VM.
  - README: Linux guests need the Hyper-V guest daemons (on Ubuntu the package
    linux-cloud-tools-virtual) to report guest OS, FQDN and IP address. New
    section under Requirements and a troubleshooting entry.

- 2026-08-12
  - Release v2.1.0
  - Checkpoint triggers no longer fire on Hyper-V Replica recovery points.
    Get-VMSnapshot returns those next to normal checkpoints, so a replica VM
    configured for additional hourly recovery points ("Abdeckung durch
    zusätzliche Wiederherstellungspunkte", e.g. 24 hours) permanently carried
    ~25 checkpoints, the oldest a day old, and kept both checkpoint triggers in
    alarm. The script now classifies every checkpoint by its snapshot type
    (Replica, AppConsistentReplica, SyncedReplica, Planned, Recovery and Missing
    are Hyper-V Replica's own, Standard is a user checkpoint) and reports the
    counts and oldest/newest figures separately. New VM Guest items:
    'Checkpoints: user count', 'Checkpoints: user oldest age', 'Checkpoints:
    user oldest name' and 'Checkpoints: replica recovery points'. The two
    existing triggers now evaluate the user figures; the total count and oldest
    age items are unchanged and still include the recovery points. The raw
    checkpoint list gained an IsReplica flag per entry.
    Needs the updated hyper-v-monitoring2.ps1 on the Hyper-V hosts, the new
    items stay unsupported with the old script.
  - Replication monitoring on the VM guest hosts. Until now replication was
    only collected in the 'vms' payload, so it could only be seen on the
    Hyper-V host, never on the Zabbix host that represents the VM itself.
    The 'vmdetails' payload now carries the same fields and the VM Guest
    template exposes them as nine items: enabled, state, mode, health,
    frequency, last sync, last sync age, primary and replica server, with
    triggers on health Critical (high) and Warning.
    Collection moved into a shared Get-ReplicationSummary so both payloads
    stay in step.
  - Alerting on a replication that stopped running. Both payloads now report
    the age of the last completed replication in seconds, computed on the
    Hyper-V host so the Zabbix server does not have to guess its timezone.
    New trigger in both templates, driven by {$VM.REPLICATION.LAG.MAX}
    (default 1h): fires when a replicated VM has not completed a replication
    within that time. Hyper-V's own health field can still read Normal while
    cycles are merely slow, so this watches the clock directly.
    Keep {$VM.REPLICATION.LAG.MAX} well above the master item interval, the
    age is only refreshed when the item runs.
    On the Hyper-V Host template this arrives as the new
    'Replication last sync age {#VM.NAME}' item prototype; it reports 0
    instead of going unsupported when the host still runs the old script.
  - Replica recovery points that stop being merged are now caught. Both
    payloads report the VM's configured recovery point count and VSS snapshot
    interval (RecoveryHistory and VSSSnapshotFrequencyHour, both already
    available from the Get-VMReplication call, so no extra cost per poll), and
    the VM Guest template exposes them as 'Replication: recovery points
    configured' and 'Replication: VSS snapshot frequency'.
    The accompanying trigger fires when a Replica mode VM holds more recovery
    points than its own settings ask for, which means Hyper-V has stopped
    merging the old ones and the avhdx chain keeps growing. One point of slack
    is allowed for the moment during a replication cycle when the newest point
    exists alongside a full history.
    This is the counterpart to the checkpoint fix above: normal checkpoint
    alerting ignores replica recovery points, this watches them against what
    was actually configured.
  - Replication throughput and reliability, from Measure-VMReplication. Nine
    new VM Guest items: pending, average and maximum replication size, average
    and maximum latency, successful, missed and errored cycles, and the length
    of the measuring window those figures refer to.
    Two new triggers with tolerant defaults, since healthy VMs do miss the odd
    cycle and log the odd error: {$VM.REPLICATION.MISSED.MAX} (default 3) and
    {$VM.REPLICATION.ERRORS.MAX} (default 5).
    Note the cycle counts are per measuring window, not lifetime totals, and
    Hyper-V resets that window on its own, so never put a change() based
    trigger on them.
    Measure-VMReplication returns every replicated VM of a host in a single
    call, about a second for a host with a dozen VMs, so the 'vms' path fetches
    it once per run and looks the values up per VM instead of calling it in the
    loop. The 'vmdetails' path measures the single VM it was asked about.
  - Per VM CPU and memory usage. The VM Guest template had no runtime CPU or
    memory items at all: everything it showed was configuration (vCPU count,
    startup/min/max memory), and the only performance counters were disk and
    network ones. Both payloads now report the runtime figures the Get-VM
    object already carries, so this costs nothing per poll: CPU usage, memory
    assigned, memory demand and demand as a percentage of assigned, plus
    heartbeat, primary and secondary operational status, smart paging file in
    use, clustered and resource metering enabled.
    Memory demand is populated even with dynamic memory switched off, so the
    pressure figure works for every VM.
    Three new triggers: memory pressure above {$VM.MEMORY.PRESSURE.MAX}
    (default 90), no heartbeat from a running VM (NoContact or
    LostCommunication, the only signal these agentless VMs give that the guest
    OS is alive), and the smart paging file being in use.
    Note CPU usage is a spot sample taken when the master item runs, not an
    average over the interval. It answers "what is it doing right now" and is
    documented as unsuitable for CPU alerting; per virtual processor
    performance counters are the right source and are not collected yet.
    Not collected, having been checked on a real host and found unusable:
    MemoryStatus and IntegrationServicesState are empty and
    IntegrationServicesVersion reads 0.0 on current guests.
  - VLAN mode per network adapter. The templates already had a VLAN item, but it
    reported AccessVlanId alone, which is ambiguous: it reads 0 for an untagged
    adapter AND for a trunk, whose configuration actually lives in the native
    VLAN and the allowed list. Three new item prototypes on the network
    discovery rule report the operation mode (Untagged, Access, Trunk,
    Private), the native VLAN and the allowed VLAN list.
    No extra cost: Get-VMNetworkAdapter already returns the complete VLAN
    setting object on .VlanSetting, the same type Get-VMNetworkAdapterVlan
    hands back, so no additional cmdlet call is needed.
  - VM security items: virtual TPM, shielded, and whether saved state and live
    migration traffic are encrypted. One Get-VMSecurity call per VM, all values
    pure configuration, everything defaulting to False on hosts where the
    cmdlet is unavailable.
    Secure Boot and its certificate template come from Get-VMFirmware, which
    fails outright on a Generation 1 VM, so it is only called when the VM is
    Generation 2. Generation 1 VMs report NotSupported, which is deliberately
    distinct from Off: they have no UEFI firmware at all.
    The accompanying 'secure boot disabled' trigger SHIPS DISABLED - plenty of
    VMs run with it off for good reason. Enable it where Secure Boot is a
    policy you enforce.
  - Differencing chain and storage QoS per virtual disk. New disk prototypes
    report the parent VHD path, whether the disk is a differencing child at
    all, and the storage QoS maximum and minimum IOPS. All four come off
    objects the script already holds (the Get-VHD result and the
    Get-VMHardDiskDrive object), so nothing extra is called.
    The parent chain is reported one level deep on purpose: walking it to the
    root costs one Get-VHD per level, and a replica VM holding 24 recovery
    points has a chain that deep, per disk, per poll.
    Note these items return an empty value rather than going unsupported when
    a disk has no parent or no QoS limit, unlike the older disk prototypes
    which treat an empty field as an error.
  - Mounted ISO images. The DVD data was collected but only ever counted; the
    template now reports how many drives have an image attached and which
    images they are, with an INFO trigger when one is left mounted. An
    attached iso blocks live migration and pins the VM to its host, which
    tends to be discovered at the worst possible moment.
  - The three VLAN prototypes added for regular adapters now exist for legacy
    adapters too, which are still in use on generation 1 VMs.
  - Per virtual processor CPU counters, as a new 'VM vCPU Discovery' rule on the
    VM Guest template. The vmdetails payload gained a 'vcpus' root, one entry
    per virtual processor, carrying the performance counter instance name
    ("<VM name>:Hv VP <n>"). Prototypes for guest, hypervisor and total run
    time.
    THE RULE SHIPS DISABLED, for performance: three counters per vCPU at a 1m
    interval is 12 agent queries a minute for a 4 vCPU VM, multiplied by the
    number of VMs on the host, on top of the ~60 per VM the disk and network
    counters already generate. The README explains where to switch it on, for
    the whole template or for a single VM.
    This is the proper source of per VM CPU utilisation; the 'CPU usage' item
    remains a spot sample and is documented as unsuitable for alerting.
  - Guest reported inventory through the KVP exchange service: OS name,
    version and build, FQDN, IPv4 addresses and the integration services
    version. This is what is running INSIDE a VM, read without any agent in
    the guest.
    The integration services version from KVP is the trustworthy one - the
    host side property reads 0.0 on current guests.
    Empty for VMs that are off, or whose KVP service is stopped or missing
    (common on Linux guests without hyperv-daemons).
    The 'vms' path reads every VM's KVP data in a single CIM query and indexes
    it by VM id, rather than querying per VM.
  - Resource metering items: average CPU in MHz, average and maximum RAM, total
    disk allocation, network in and out, average normalized IOPS, average
    latency and the length of the metering period.
    These report 0 until resource metering is enabled per VM with
    Enable-VMResourceMetering, and the script checks the ResourceMeteringEnabled
    flag before calling Measure-VM, so hosts that never enable it pay nothing.
    Unlike the CPU usage spot sample, the metered CPU figure is a true average
    over the period.
  - The heartbeat trigger no longer fires on VMs that never had a heartbeat.
    Reported from a real deployment: a guest with no Hyper-V integration
    components - an appliance, an unsupported OS, a Linux guest without
    hyperv-daemons - is reported as NoContact permanently, because it never had
    contact to lose, and the trigger treated that as a hung VM.
    It now also requires the guest to report an OS name over the KVP exchange
    service. A guest with no integration components publishes nothing, so an
    empty OS name means "never talks to the host" rather than "stopped talking".
    A guest that hangs keeps its last published KVP values, so a genuine hang
    still alerts.
    New {$VM.HEARTBEAT.CHECK} macro (default 1) switches the check off for a
    single VM host, for anything the automatic filter does not catch.
    Template change only, no need to redeploy hyper-v-monitoring2.ps1.
  - The VM dashboard's Overview page now leads with the VM's actual state.
    It only ever showed disk and network graphs plus the problem list, so
    opening a VM told you its throughput and nothing about the machine.
    Twelve value widgets across the top: state, uptime, CPU usage and memory
    pressure; guest OS, guest IPv4, heartbeat and user checkpoint count;
    replication mode, health and last sync age, and whether an ISO is mounted.
    The graphs moved down accordingly.
    The CPU tile is labelled "spot sample" for the same reason the item is:
    it is the value at the moment the master item ran, not an average.
  - Replication page on the VM dashboard. The VM Guest template's dashboard
    gained a second page, 'Replication', with four graphs: latency and lag
    (average and maximum cycle latency, time since the last replication, and
    the configured frequency as a reference line), replication size (pending,
    average and maximum), cycles (successful, missed, errors) and replica
    recovery points (points held against points configured, with the user
    checkpoint count alongside).
    The existing page is now named 'Overview'.

- 2026-08-10 (part of v2.1.0)
  - README: added a Requirements section and a troubleshooting section keyed on
    the actual error messages (#39). It now states that the Hyper-V host needs
    a Zabbix Agent interface, and that the VM guest items are passive checks,
    so the server has to be able to reach the agent on port 10050. The host
    template is active and the guest template is passive, which is why a
    firewalled or Zabbix Cloud setup shows a perfectly healthy Hyper-V host and
    nothing but unavailable VMs. On site Zabbix proxy is the recommended fix.

- 2026-08-10
  - Release v2.0.6
  - Checkpoint monitoring (#47). The script already collected checkpoints but
    nothing consumed them. hyper-v-monitoring2.ps1 now also reports the oldest
    and newest checkpoint (name, creation time, epoch and age) in both the
    'vms' and the 'vmdetails' payload, and the VM Guest template exposes count,
    type, oldest/newest name, creation time and age, plus the raw list.
    Two new triggers: too many checkpoints ({$VM.CHECKPOINT.COUNT.MAX},
    default 3) and a checkpoint left behind ({$VM.CHECKPOINT.AGE.MAX},
    default 7d). Ages are computed on the Hyper-V host, so the Zabbix server
    does not have to guess the host's timezone.
  - The whole vm_info block was collected every poll and thrown away: no item
    in either template read a single field of it (#45 "I dont see any
    informations about the VMs like memory, CPU only Disks and NICs"). The VM
    Guest template now has 38 dependent items covering state, status, uptime,
    generation, configuration version, vCPU count/reserve/limit/weight, memory
    startup/min/max/dynamic/buffer/weight, autostart and autostop behaviour,
    config/checkpoint/smart-paging paths, notes, adapter/disk/dvd counts and
    the integration services. All are dependent on the existing master item,
    so they cost no additional agent or script calls.
  - Two new triggers on VM health: status not 'Operating normally' (warning)
    and VM not running (info, disable where VMs are legitimately off).
  - {#VM.INTEGRATION.INFO} is now part of the vmdetails payload too.
    Get-VMIntegrationService was already being called there and its result
    discarded.
  - Performance (#40):
    - The VM details poll interval is now the {$VM.DETAILS.INTERVAL} macro.
      The default stays 10m, so nothing changes unless you tune it. Every poll
      starts a powershell.exe, imports the Hyper-V module and runs Get-VHD over
      each disk, once per VM, so on a host with 20 VMs the 10m default is one
      such run every 30 seconds. Raise the macro to 30m or 60m on busy hosts.
    - The 21 disk performance counters now poll every 5m instead of every 1m.
      16 of them are queried on demand, so that is five times fewer agent
      queries per disk per VM.
    - The five disk counters that carry an averaging window (latency, read and
      write bytes/sec, read and write operations/sec) now average over 300s
      instead of 30s, so the value covers the whole 5m interval rather than
      sampling 30 seconds out of every 300. Note this changes their item key,
      so Zabbix treats them as new items and their history starts fresh.
      The agent samples these counters once a second regardless of the polling
      interval, so the change is about data quality, not agent load.
    - Network counters are left at 1m.
  - Refactor: checkpoint and integration service collection moved into
    Get-CheckpointSummary / Get-IntegrationServiceInfo so both payloads expose
    identical fields instead of duplicating the loops.
  - Fixed three further problems reported in #45:
    - The 'Replication Data' item prototype was a dependent item with no
      preprocessing and no explicit value type, so it defaulted to
      Numeric (unsigned) and received the entire VM array. It failed on every
      discovered VM with 'Value of type "string" is not suitable for value type
      "Numeric (unsigned)"'. It is now a TEXT item that extracts just its own
      VM's record. Its key also had a stray $ (hyperv.vm.data[${#VM.ID}]).
    - The replication items threw ZBX_UNSUPPORTED whenever a field was empty,
      which is the normal case for a VM without replication: no primary
      server, no replica server and no last sync time. Every non replicated VM
      therefore had three permanently unsupported items. They now return an
      empty value ("0" for the numeric replication frequency) and only throw
      when the VM itself is missing from the payload.
    - The calculated 'Hyper-V Host free memory' item needs vm.memory.size[total]
      and vm.memory.size[used], which come from a windows agent template and
      not from this one. That requirement is now documented in the item, in the
      template description and in the readme, instead of surfacing as
      'Cannot evaluate function: item ... does not exist'.

- 2026-08-10
  - Release v2.0.5
  - Fix #54: VM discovery failed on Hyper-V hosts with exactly one VM, with
    'Cannot find the "data" array in the received JSON object'. Piping an array
    to ConvertTo-Json unrolls it, so a single VM was emitted as a bare JSON
    object instead of an array. All discovery functions now serialize via
    ConvertTo-Json -InputObject. Hosts with zero VMs returned empty output
    before and now correctly return [].
  - Same fix applied to the embedded {#VM.NETWORK.INFO} / {#VM.DISK.INFO} /
    {#VM.DVD.INFO} / {#VM.INTEGRATION.INFO} / {#VM.CHECKPOINT.INFO} and
    {#HOST.VIRTUAL.SWITCHES} payloads, which had the same single-element
    problem (a VM with one nic, one disk, ...)
  - Developers.md: removed the stale notes about the xml/json counter cache and
    the RebuildCache command, which only existed in the v1 script

- 2026-06-11
  - Release v2.0.4
  - Removed a redundant agent/script call: the "Hyper-V VM Discovery" LLD rule
    is now a dependent rule on the hyperv.discovery.vms master item instead of
    polling the agent on its own schedule. Dropped the duplicate
    hyperv.discover.vms UserParameter from hyper-v.conf. This saves one full
    ~30s VM enumeration per discovery cycle.
  - hyper-v-monitoring2.ps1: replaced the remaining deprecated
    [System.Net.Dns]::GetHostByName() call (the v2.0.3 fix missed one of the
    two occurrences)
  - Host dashboard: added a "Hyper-V Host Memory" graph (free memory + memory
    pressure on a second axis), VMs-running / Total-VMs / vmms-service-state
    value tiles, and a Current problems widget
  - VM Guest dashboard: added a Current problems widget

- 2026-06-11
  - Release v2.0.3
  - Added data-collection health triggers on the Hyper-V host template: alert
    when the host data or VM master data item stops receiving data (catches an
    unsigned/blocked script, wrong path, or a stopped agent)
  - hyper-v-monitoring2.ps1: replaced the deprecated
    [System.Net.Dns]::GetHostByName() with GetHostEntry() for host FQDN
    resolution

- 2026-06-11
  - Release v2.0.2
  - Removed stale, disabled VM host prototype that still referenced the
    obsolete {#VMNAME_SAFE}/{#VMNAME}/{#VMHOST} LLD macros
  - Renamed the "Hyper-V VM Disk Discovery" rule to
    "Hyper-V VM Host Prototype Discovery" and added a description, since it
    creates one Zabbix host per VM (not per disk)
  - Added ZabbixAgentScriptSigner.ps1 helper to sign the monitoring script for
    AllSigned/RemoteSigned environments (based on PR #46 by AnthonyTepach),
    with a -ScriptPath parameter, admin requirement, signature timestamping,
    and documented signing/trust risks in the README

- 2025-12-02
  - Release v2.0.1
  - Fix some filenames in the readme.md file

- 2025-10-09
  - Release v2.0.0
  - Complete rewrite of LLD logic and related templates

- 2025-09-22
  - Better handling of special characters in VM names

- 2024-11-20
  - Switch item prototypes in VM Guest template to Zabbix passive agent

- 2024-11-13
  - Switched performance counters to work with all OS languages.
    Thanks to the new perf_counter_en zabbix item.
	Updated documentation
