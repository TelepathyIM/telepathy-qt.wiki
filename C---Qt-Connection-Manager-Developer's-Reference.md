## Project structure

Reference project layout:

    cmake/modules/Find<Libname>.cmake
    rpm/telepathy-<name>.spec
    src/<name>.manager
    src/CMakeLists.txt
    src/connection.cpp
    src/connection.hpp
    src/dbus-service.in
    src/main.cpp
    src/protocol.cpp
    src/protocol.hpp
    CMakeLists.txt
    README.md
    COPYING

## Code style
It is recommended to follow Qt/KDE coding conventions.

## Common patterns in connection manager source code

### Connection class

A typical Connection class definition starts like this:

    class <Name>Connection : public Tp::BaseConnection
    {
        Q_OBJECT
    public:
        <Name>Connection(const QDBusConnection &dbusConnection,
                const QString &cmName, const QString &protocolName,
                const QVariantMap &parameters);
        ~<Name>Connection();
        
        static Tp::AvatarSpec getAvatarSpec();
        static Tp::SimpleStatusSpecMap getSimpleStatusSpecMap();
        static Tp::RequestableChannelClassSpecList getRequestableChannelList();
        
        void doConnect(Tp::DBusError *error);
        void doDisconnect();
        
        Tp::BaseChannelPtr createChannelCB(const QVariantMap &request, Tp::DBusError *error);
    
        QStringList inspectHandles(uint handleType, const Tp::UIntList &handles, Tp::DBusError *error);
        Tp::UIntList requestHandles(uint handleType, const QStringList &identifiers, Tp::DBusError *error);
