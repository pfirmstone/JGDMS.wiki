Welcome to the river-internet wiki!

The name River-Internet is tongue in cheek, the intent is actually to provide a secure version of River / Jini, over IPv6 networks.

# Goals (under development):
* TLSv1.2 by default, with support for the latest cyphers, including elliptic curve cryptography.
* Updated ConfidentialityStrength constraint for STRONG encryption.
* Atomic serialization, for services and clients, to fix security issues that would be present using standard java serialization.
* An additional default interface method added to net.jini.core.lookup.ServiceRegistrar, with this new method, lookup search results are returned as dynamic bootstrap proxy's provide interfaces to obtain Entry attributes, smart proxy, constraints and ServiceUI directly from distributed service providers after authentication.
* IPv6 Discovery
* Deprecation of existing ProxyTrust interfaces and classes, these are complex and don't protect against deserialization of unverified / unknown data, before trust (authentication) has been established over the connection, even worse, to establish the connection requires deserialization of unverified code and data.
* Smart proxy codebase jar files contain required permissions, the client can configure for a default set of permissions to grant to smart proxy's, the actual permissions granted will be the intersection of the sets of those required by the proxy and those the client allows, providing clients a way to limit proxy functionality for security reasons if necessary, while adhering to least privilege principles to limit security vulnerabilities.

## Atomic Serialization example:
    import java.io.IOException;
    import java.io.InvalidObjectException;
    import java.io.ObjectOutputStream;
    import java.io.Serializable;
    import java.rmi.RemoteException;
    import java.util.ArrayList;
    import java.util.Collections;
    import java.util.LinkedList;
    import java.util.List;
    import net.jini.core.lookup.ServiceMatches;
    import org.apache.river.api.io.AtomicSerial;
    import org.apache.river.api.io.AtomicSerial.GetArg;
    import org.apache.river.api.io.Valid;

    @AtomicSerial
    class Matches implements Serializable {

        private static final long serialVersionUID = 2L;

        /**
         * ServiceMatches.items as an ArrayList of Item
         *
         * @serial
         */
        private final List items;
        /**
         * ServiceMatches.totalMatches
         *
         * @serial
         */
        private final int totalMatches;
    
        Matches(GetArg arg) throws IOException{
            this(Valid.copyCol(arg.get("items", null, List.class),
			           new LinkedList<Item>(),
			           Item.class),
	            arg.get("totalMatches",0)
            );
        }

        /** Simple constructor. */
        Matches(List items, int totalMatches) {
	        this.items = items;
	        this.totalMatches = totalMatches;
        }

        /** Converts a Matches to a ServiceMatches. */
        ServiceMatches get() throws RemoteException {
	        return new ServiceMatches(Item.toServiceItem(items), totalMatches);
        }
    
        private void writeObject(ObjectOutputStream out) throws IOException {
	        out.defaultWriteObject();
        }
    }



