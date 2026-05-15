Load Balancing
Fault Tolerance: 

    Automatically reroutes traffic away from dead nodes to live ones.
    
    High Availability: Spreads workloads across multiple zones and regions globally.
    
    Latency Reduction: Yes. Anycast routing connects users to the nearest Google edge node.
    
    Health Checks: Periodic status pings. Mandatory to stop sending traffic to crashed servers.
    
    Reverse Proxy Diff: Load balancers distribute traffic; reverse proxies handle single-server offloading (SSL/caching). Modern LBs do both.
    
    URL Maps: Contextual routing. Example: /api/* goes to VMs, /static/* goes to Cloud Storage.
    
    Anycast IP: One single IP routing traffic globally to the nearest operational datacenter.
    
Cloud Armor: 

    Layer 7 Web Application Firewall (WAF) and DDoS protection.Purpose: Blocks web exploits (SQLi, XSS) and high-volume botnet attacks.

    OSI Layer: Operates at Layer 7 (Application) and Layer 4 (Transport).

    VPC Firewall Diff: VPC rules filter basic IPs/ports (L3/L4). 

    Cloud Armor inspects HTTP payload data (L7).

    Rate Rules: Limits request frequencies to prevent brute-force attacks and scraping.

    reCAPTCHA: Integrates at the edge to test and block automated bot traffic.

Cloud CDN:

    POPs: Points of Presence. Edge caches physically located close to users.

    File Types: Static assets (images, videos, CSS, JS files).

    Origins: Cloud Storage, Compute Engine VMs, and external web servers.

    Security: Absorbs volumetric Layer 7 DDoS attacks directly at edge locations.

    Enterprise Use: No, not always. Dynamic or personalized data gains no caching benefit.

    TTL: Time-To-Live. Timer defining how long an asset stays cached before checking the origin.

References:

    https://docs.cloud.google.com/load-balancing/docs/url-map
    https://cloud.google.com/blog/topics/developers-practitioners/google-cloud-global-external-https-load-balancer-deep-dive
    https://docs.cloud.google.com/armor/docs/rate-limiting-overview
    https://docs.cloud.google.com/armor/docs/bot-management
    https://www.geeksforgeeks.org/cloud-computing/what-is-google-cloud-cdn/
    https://docs.cloud.google.com/cdn/docs/web-security-best-practices
    https://docs.cloud.google.com/cdn/docs/overview
    https://www.google.com