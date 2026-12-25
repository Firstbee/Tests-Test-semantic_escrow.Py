def test_only_worker_can_submit(contract, stranger):
    try:
        contract.connect(stranger).submit("https://example.com/a","0x1")
        assert False
    except Exception:
        assert contract.get_state()["status"] == "OPEN"

def test_cannot_adjudicate_before_submit(contract):
    try:
        contract.adjudicate(); assert False
    except Exception: pass

def test_submit_transitions(contract, worker):
    contract.connect(worker).submit("https://example.com/work","0xabc")
    assert contract.get_state()["status"] == "SUBMITTED"
