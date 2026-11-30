Everything TAS II shares with other TAK clients is Cursor on Target (CoT): positions, markers, shapes, routes, chat, alerts. This page covers the CoT model, the transports that carry it and how received messages reach the map.

## The CoT model

`sa.core.cot.CotEvent` is one event: uid, type, how, the time, start and stale times, the point (latitude, longitude, height above the ellipsoid, and circular and linear error), and the `<detail>` element. Unknown detail is kept as received in `XmlElement` trees, so an event that passes through TAS II goes out with everything other clients put in it.

| Class | What it does |
| --- | --- |
| `CotXml` | Parses and writes CoT XML. The parser refuses DTDs and external entities. |
| `TakProtocol` | Encodes and decodes TAK Protocol version 0 (XML) and version 1 (protobuf), for the mesh and for streams. |
| `CotBuilders` | Builds the messages we send: our position beacon, deletes, markers and the rest. |
| `GeoChat` | Reads and writes chat messages as ATAK writes them. |
| `TakRoutes` | Routes in ATAK's `b-m-r` format. |
| `TakGraphics` | Reads how an item should be drawn: shape, colors, line style, labels. |
| `DataPackages` | TAK data packages, the zip files other clients exchange. |

CoT types are hierarchical strings. `a-f-G-U-C` is an atom (`a`), friendly (`f`), ground (`G`), unit (`U`), combat (`C`). `b-` types are bits of data such as chat and alerts, and `t-` types are control traffic. `sa.core.cot.Affiliation` reads the affiliation letter.

When you add a new kind of message, find out how ATAK writes it first. Use the `.proto` files and README in the ATAK-CIV `takproto` folder for the protobuf form, and capture real traffic from ATAK or WinTAK with `tools/interop/cot_capture.py` for the XML. Build your test fixtures from those captures, not from what you expect the message to look like.

## Transports

All transports live in `net` and hand decoded events to a `CotSink`:

```java
public interface CotSink {
    void accept(CotEvent event, String source);
}
```

`accept` is called on the transport's own thread. The `source` string says where the event came from, such as `mesh`, `direct` or a server's label.

| Transport | What it is |
| --- | --- |
| `MeshTransport` | UDP multicast on the local network: SA on 239.2.3.1:6969 and chat on 224.10.10.1:17012. Sends TAK Protocol version 0. |
| `DirectLink` | Point-to-point TCP, listening on 4242 or the next free port up to 4251. ATAK sends chat and alerts to the endpoint in our beacon this way rather than over multicast. |
| `TakServerConnection` | A stream to a TAK Server over TCP or TLS, which reconnects until stopped. It asks the server for protocol version 1 and stays on XML if the server does not agree. |
| `StreamDecoder` | Splits a server stream into events in XML or protobuf mode, and refuses a single message over 8 MB. |
| `CotPorts` | Extra inputs and outputs the user adds in Network Preferences, such as a UDP port to listen on or a host to copy reports to. |

TLS connections check the server's certificate and name. A user can add a trust store for a private CA, and can choose to also trust the system's CAs. Do not add an option that turns checking off.

## From the network to the map

`sa.app.comms.Comms` owns every transport and is the `CotSink` for all of them. For each event it:

1. Drops our own beacon and pointers coming back to us.
2. Handles deletes (`t-x-d-d`) by removing the item they name.
3. Handles alerts and alert cancels, which also notify the user.
4. Sends chat to the Chats pane instead of the map.
5. Drops other control traffic (`t-` types).
6. Puts everything else into `MapItemStore` with `putLater`, which moves to the event thread, marked with its origin: the mesh, a server, or ours if its `<creator>` is our uid.

`Comms.publish(event)` goes the other way and sends to the mesh, every connected server and the user's extra outputs. Range fans never leave TAS II, since other clients cannot draw them.

## Testing against other clients

- `tools/interop/mesh_peer.py` is a fake ATAK peer that sends its position on the mesh for a set time and reports what it hears. `--iface 127.0.0.1` keeps it on loopback.
- `tools/interop/cot_capture.py` records CoT traffic from other TAK clients on the local network.
- `tools/interop/replay.py` replays captured traffic.
- A firewall that drops inbound multicast blocks mesh tests on one machine. Run the app with `-Dsa.mesh.interfaces=lo` and the peer on loopback instead.
- To test against a TAK Server without one of your own, any server that speaks the TAK streaming protocol on TCP 8087 works for plain connections.

Before you call a change to messaging done, check it against a real ATAK or WinTAK device both ways: what they send shows correctly in TAS II, and what TAS II sends shows correctly on them.

## Ports

The Linux packages open these in UFW or firewalld, and the app offers to open them where no installer has:

| Port | Use |
| --- | --- |
| UDP 6969 | Mesh SA |
| UDP 17012 | Mesh chat |
| TCP 4242 to 4251 | Direct links |

If you add a listener, add its port to `packaging/linux/ufw-tas-ii`, `firewalld-tas-ii.xml` and `tas-ii-firewall`, to the Windows rules in `FirewallSetup`, and to the README.
