# API documentation  
Base url: `/api`
##  `/ping` - ping server:
response: `pong`
## `/packet` - packet manipulation:
- `/input/save` - save packet:
  - request:  
    <pre>
    {
        "arrival_time": [ISO date string],
        "src_ip": [source ip string],
        "dst_ip": [destination ip string],
        "protocol": [transport level protocol string],
        "service": [application level protocol string],
        "spkts": [sent packets int],
        "dpkts": [received packets int],
        "sbytes": [sent bytes int],
        "dbytes": [received bytes int],
        "src_port": [source port int],
        "dst_port": [destination port int],
        "additional_data": [additional data json dict]
    }
    </pre>
  - response
    <pre>
    {
        "uuid": [UUID string],
        "arrival_time": [ISO date string],
        "src_ip": [source ip string],
        "dst_ip": [destination ip string],
        "protocol": [transport level protocol string],
        "service": [application level protocol string],
        "spkts": [sent packets int],
        "dpkts": [received packets int],
        "sbytes": [sent bytes int],
        "dbytes": [received bytes int],
        "analysis_result": {
            "timestamp": [ISO date of analysis string],
            "analysis_result": [analysis result string]
        },
        "additional_data": [additional data json dict]
    }
    </pre>
- `output/get` - get packets
  - url params:
    - `from_date`, `to_date` [yyyy-MM-dd'T'HH:mm:ss] - filter packets between dates
    - `offset`, `limit` [int] - list packets by pages
  - response:
    <pre>
    [
        {
            "uuid": [UUID string],
            "arrival_time": [ISO date string],
            "src_ip": [source ip string],
            "dst_ip": [destination ip string],
            "protocol": [transport level protocol string],
            "service": [application level protocol string],
            "spkts": [sent packets int],
            "dpkts": [received packets int],
            "sbytes": [sent bytes int],
            "dbytes": [received bytes int],
            "analysis_result": {
                "timestamp": [ISO date of analysis string],
                "analysis_result": [analysis result string]
            },
            "additional_data": [additional data json dict]
        }
        ...
    ]
    </pre>